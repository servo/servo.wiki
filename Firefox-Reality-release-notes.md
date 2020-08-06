Documentation: https://github.com/servo/servo/blob/master/docs/hololens.md

# Version 1.2

New features:
- added an in-app web console (press the developer tools button next to the URL bar)
- added a panel to enable experimental/incomplete features that are disabled by default
- launching the app via a fxrmin:// URL instead of http:// brings up a kiosk mode with no browser UI (eg. fxrmin://www.servoexperiments.com/webxr-particles/)
- [remote developer tools](https://github.com/servo/servo/wiki/Devtools) now supports Firefox 79 & 80

Web content features:
- [dynamic imports](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import#Dynamic_Imports) are now supported for JS modules
- added WebAudio support for [MediaStreamAudioSourceNode](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamAudioSourceNode) and [MediaStreamAudioDestinationNode](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamAudioDestinationNode)
- added support for [ReadableStream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream)
- Unity WebXR content now loads

Fixes:
- The most recent page contents will now be fetched when reloading a page 
- The remote devtools port now remains constant between browser sessions
- self-signed SSL certificate errors can now be bypassed
- Focusing a text input now causes the on-screen keyboard to appear
- SSL websocket connections can now be opened
- Launching the app from a fxr:// URL now shows the full browser UI
- Network requests now include the Referer (sic) header
- Blank and srcdoc iframes can now perform network requests

Known issues:
- CanvasRenderingContext2d.fillText does not draw any text ([#27515](https://github.com/servo/servo/issues/27515))