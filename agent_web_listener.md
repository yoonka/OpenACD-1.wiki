Allows access to the agent web widget and built in agent web ui.  See [[Agent-web-widget]] for more information on how to use the web widget.

# Configuration

The web listener can be set to run on http, https, or both.  Each needs to run on their own port.

# Future Improvements

* Use of [Webmachine](https://github.com/basho/webmachine) for the backend instead of a raw mochiweb installation
* Use of websockets instead of a javascript poll
* jquery and jquery-ui for the ui instead of dojo

---

back to [[Configuring Modules]]