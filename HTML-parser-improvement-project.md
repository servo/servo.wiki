**Background information**: Servo uses a HTML parser implementation called [html5ever](https://github.com/servo/html5ever/). It works great, but it has several missing features that prevent correct implementation of related features in Servo. The goal of this project is to correct that!

Goals:
* fix https://github.com/servo/servo/issues/9604
* create infrastructure for [document.write](https://html.spec.whatwg.org/multipage/webappapis.html#document.write()) (see [proof-of-concept](https://github.com/servo/servo/issues/3704#issuecomment-128985575))