To facilitate using OpenACD in conjunction with out web based tools, a widget back-end is available.  The widget's goal is to allow 3rd party developers to build a unique ui for OpenACD without needing to implement that "hard stuff" like the long poll or the exact login procedure.  In addition, the need for a specific javascript library is removed.

To use the widget, the browser must support window.postMessage.  This is implemented in Firefox 3.0+, Chrome, Safari 4.0+, Internet Explorer 8.0+, and Opera 9.5.

## Loading the Widget ##

Loading the widget is a two step process:

11. load the widget.js file from OpenACD
11. call the provided load function.

The following is a very simple page:

    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
    <html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
        <title>Agent UI</title>
    </head>
    <body>
    Just some text.
    <script type="text/javascript" src="http://openacd.example.com:5050/widget.js"></script>
    <script type="text/javascript">
        var acdConnection = OpenACD.loadWidget('http://openacd.example.com:5050', 'iframeId');
    </script>
    </body>
    </html>

## Sending Commands ##

Once the widget is loaded, you are read to send it commands.  To issue a command, use the postMessage function of the returned object when loading the widget.  A command consists of a json strigified object with a request id, a function name, and list of arguments.  If the argument list is 1 item, the item does not need to be wrapped in an array.

For the purpose of this example, assumed toJson and fromJson are defined elsewhere.  The first command you'll want to do is login:

    <script type="text/javascript">
        var openacdServer = 'http://openacd.example.com:5050';
        /* create the widget */
        var acdConnection = OpenACD.loadWidget(openacdServer, 'iframeId');
       /* build the request */
        var request = {
            'id':1,
            'function':'set',
            'args':{
                'username':'agent',
                'password':'Password123'
            }
        };
        /* send the request.  The second parameter ensures the request is going to the correct server.
        See [window.postMessage Documentation](https://developer.mozilla.org/en/DOM/window.postMessage)
        for more information */
        acdConnction.postMessage(toJson(request), openacdServer);
    </script>

But wait, even though you can see the change on the server side, you don't get any reply.  What gives?  This is because using postMessage is an asynchronous process.  The OpenACD widget will send a message to the parent window using postMessage once it's done.

## Getting Replies ##

To get replies from the widget, a handler for post messages needs to be set up.

    <script type="text/javascript">
        var openacdServer = 'http://openacd.example.com:5050';
        var acdConnection = OpenACD.loadWidget(openacdServer, 'iframeId');

       /* Set up the postMessage listener */
       var receiveMessage = function(messageEvent){
           /* a filter in case the page receives postMessages from multiple iframes. */
           if(messageEvent.source != acdConnection){
               return;
           }
           /* Check to ensure the internal url of the iframe for OpenACD has not changed */
           if(messageEvent.origin != openacdServer){
               return;
           }
           /* the most basic handler:  a logger */
           console.log(fromJson(messageEvent.data));
       }
       /* build a request */
        var request = {
            'id':1,
            'function':'set',
            'args':{
                'username':'agent',
                'password':'Password123'
            }
        };
        /* send the request.  The second parameter ensures the request is going to the correct server.
        See [window.postMessage Documentation](https://developer.mozilla.org/en/DOM/window.postMessage)
        for more information */
        acdConnction.postMessage(toJson(request), openacdServer);
        /* the reply should appear in the javascript console */
    </script>

The message received from OpenACD, once de-jsoned, will look like:

    {
        'id':any() // Original Id of the request
        'success':true|false // If the request succeeded or not
        'result':any // If the request succeeded and was for data, this will contain that result.
        'errcode':string() // If the request failed gracefully, the error code for use in translation
        'message':string() // If the request failed gracefully, an error message in english.  May be more specific than errcode.
        'error':any() // If the request threw an exception, this will be the exception.
    }

All well and good, but what about events from the server, such as going ringing?  Those are sent through the same method, though the object structure is different.

    {
        'channel':string() // An hint as to what kind of event this is.
    }

There will be many other properties than 'channel', which will be enumerated in the final section.

## Handling Browser Reloads ##

To handle the case where an agent reloads the browser, the cookie needs to be checked and the long poll restarted if that passes.  This means a bit of extra checking.

    <script type="text/javascript">
        var openacdServer = 'http://openacd.example.com:5050';
        /* create the widget */
        var acdConnection = OpenACD.loadWidget(openacdServer, 'iframeId');

        /* Set up the postMessage listener */
       var receiveMessage = function(messageEvent){
           /* a filter in case the page receives postMessages from multiple iframes. */
           if(messageEvent.source != acdConnection){
               return;
           }
           /* Check to ensure the internal url of the iframe for OpenACD has not changed */
           if(messageEvent.origin != openacdServer){
               return;
           }
           var event = fromJson(messageEvent.data);
           if(event.id && event.id == "checkCookie"){
                if(! event.success){
                    /* If checking the cookie failed, we likely need to do a full login */
                    acdConnection.postMessage(
                        toJson({'id':1,'function':'set',args:{username:'agent',password:'Password123'}}),
                        openacdServer
                    );
                    acdConnection.postMessage(toJson({'id':2,'function':'login'}), openacdServer);
                }
                /* Otherwise the poll has been started for us, and life is good */
            }
           /* the most basic handler:  a logger */
           console.log(fromJson(messageEvent.data));
       }
       acdConnection.postMessage(toJson({id:'checkCookie','function':'checkCookie'}), openacdServer);
    </script>

## Events and Replies ##

Coming soon!