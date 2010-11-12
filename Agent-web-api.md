OpenACD web Interface:

OpenACD's web interface is the most complete interface option available.
It uses post and json exclusively, with many common tasks contained in the 
url directly.  This is likely the best option to control agent state when a 
web browser is used as the human interface component as it keeps functions 
that only effect OpenACD's state within OpenACD.

Requirements for the client:
* can make GET and POST requests
* can store cookies
* can encrypt using rsa.
* long polling (to receive events).

Requests are made either with GET where there are only simple arguments, or 
POST for more complex requests.  Results will always be in a json format, 
with a boolean property labeled "success".  If "success" is false, there 
will usually be a property labeled "message" containing a human-readable 
description of what happened.  The error logs will also describe what went 
wrong.

Sudden connection lose during a request should not be paniced about, and 
merely considered the result of a mal-formed request that should not be 
repeated.  After such such an issue, the agent will still be logged in, in 
a consistant state.

The login procedure is:
1 check/request a new cookie
2 request a salt
3 submit an encrypted username and password
4 start a long poll.

Login example:

For the example, our user will be agent John Doe with a login name of 
johnd.  His Sip registration will be johnd@sip.example.com.  His password 
will be Password123.  OpenACD running at openacd.example.com:5050.

1 check/request a new cookie
URL:  http://openacd.example.com:5050/checkcookie
POST:  none
COOKIE:  Optional
PURPOSE:  Load the state of a logged in agent, or start the login procedure.
SUCCESS RETURN:
	login:  <login_name>
	profile:  <profile_name>
	state:  <state_name>
	statedata:  <state_data>
	statetime:  <time_agent_entered_state>
	timestamp:  <server_time>
	(optional) mediaload:  <media_specific_data>

	<media_specific_load> is data that a particlar media type wants to
	expose to the agent if the agent is oncall.  For example, an agent 
	oncall with an email would receive some basic information about the 
	email message in the mediaload property.
FAILURE RETURN:
	- If the request is sent with no cookie, a failure is indicated and a 
		new cookie is issued.  The message sent indicates this.
	- If the request is sent with a cookie that is not associated with any 
		session (logged in or not) on the server, a new cookie is issued. 
		Again, the message will indicate this.
	- If a request is made with a cookie that is registered on the server, 
		but is not yet associated with an agent, no new cookie is issued.  
		Again, the message indicates this.
	In all cases, if a cookie is issued by the server, it MUST override 
		what the client has.

2 request a salt
URL:  http://openacd.example.com:5050/getsalt
POST:  none
COOKIE:  optional
PURPOSE:  Set up a nonce and get the rsa public key.
SUCCESS RETURN:
	message:  "Salt created, check salt property"
	salt:  <salt_integer>
	pubkey:
		E:  <pub_key_e>
		N:  <pub_key_n>

	<pub_key_e> and <pub_key_n> are used to encrypt the password and salt 
	in a reversible fasion.  This way OpenACD will be able to us any 
	integration to check the username and password.  This also means the 
	password is never sent in the clear.
FAILURE RETURN:
	None; this will set up a cookie if one doesn't exist, and there is no 
	harm to a currently logged in agent requesting a new salt.

3 submit an encrypted username and password
URL:  http://openacd.example.com:5050/login
POST:  	username
	password
	voipendpoint
	(optional) voipendpointdata
	(optional) useoutbandring
COOKIE:  required
PURPOSE:  Authenticate and start the agent
SUCCESS RETURN:
	profile:  <profile_name>
	statetime:  <timestamp_current_state_started>
	timestamp:  <server_time>

	In order for the password decryption to work, the password must be 
	encrypted using the information received in the 'getsalt' step using 
	RSA.  Using the existing web gui as an example, the password is 
	encrypted via a the javascript libarary jsbn:
		var getSaltPubKey = getSaltResult.pubkey;
		var rsa = new RSAKey();
		rsa.setPublic(getSaltPubKey.N, getSaltPubKey.E);
		rsa.encrypt(getSaltResult.salt + password);
	Order of the password and salt is important.  If voidendpointdata is 
	not defined, then it is assumed the agent has registered to the sip 
	endpoint with their username.  Using our example agent, with no 
	voipendpointdata provided, OpenACD would assume he has a softphone 
	registed as johnd.
FAILURE RETURN:
	Many, many causes.  Has the usual success and message properties, as well as pertinant log messages.

4 start a long poll
URL:  http://openacd.example.com:5050/poll
POST:  none
COOKIE:  required
PURPOSE:  Allow for push events, and inform the server that the agent is 
	indeed still around.
SUCCESS RETURN:
	data:	[
		command
		...
	]

	A request to this url will not return immediately.  It will return when 
	new data is available, such as the agent changes state, or a supervisor 
	sends a message to the agent.  The number of possible messages this 
	holds is limited only be the number of media or features to be 
	implemented.  Each object in the data property SHOULD have a command 
	property.  Other properties are arguments to that command.  A handful 
	of the common commands and associated properties:
	
	command		properties				description
	-------		----------				-----------
	astate		statename				The agent has changed state, and  
				(optional) statedata	the ui should reflect this.

	mediaload	media					When an agent goes on call, or is
				(optional) fullpane		in a call that can be handled 
										through this connection, the media
										places this command, instructing
										the agent ui to request more data.
										See /media under requests.

	 mediaevent	media					If the media is able to communicate
				event					directly to the ui (like email),
				...						it will put asynchronous events 
										(like the sending of an email) into
										the poll queue.  Additional 
										parameters would be handled by 
										media specific agent ui plugins 
										(like email's email_media.js).

	aprofile	profile					The agent has been put into a new
										profile.

	urlpop		url						Tells the agent ui to open the url
				name					in a new window, tab, or area
										'name'.

	blab		text					A supervisor has sent a message to
										the agent.  The contents are text.
FAILURE RETURN:
	There are two modes of failure:  an http status of 403, or the usual
	json object with a success:false and message.  In the first case, the 
	agent ui SHOULD assume the agent has been logged out, and present the
	agent with a new login screen.  In the second case, ensure that only
	one agent ui is using a given cookie, then restart the poll.  Note that
	if too much time passes between polls, the agent will be automatically
	logged out when they are no longer on an out of band call.

