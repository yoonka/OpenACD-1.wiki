Testing the agent dialer:

curl -d "node=freeswitch@node&client=00990099&exten=553&number=1010&skills=english" http://localhost:9999/dialer && echo

the && echo can help display in the shell because the JSON return isn't newline terminated.