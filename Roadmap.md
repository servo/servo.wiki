
## Roadmap H2'23-H1'24

![Servo Roadmap H2'23-H1'24. Details in the content of this wiki page.](https://servo.org/img/servo-h2-23-h1-24-roadmap.png)

* Project reactivation (community & governance) [Q3'23-Q4'23]
  * Continue with Servo project reactivation, doing activity on both community and governance.
* Project outreach (collaborators, partners, sponsors, etc.) [Q3'23-Q2'24]
  * Carry on the outreach efforts to spread the word about the project and looking to attract more companies, collaborators and partners interested in work, participate and fund the project.
* Main dependencies upgrade (WebRender, Stylo, etc.) [Q3'23-Q4'23]
  * The work to upgrade Stylo and Webrender is ongoing, and we plan to look into other depedencies (like SpiderMonkey) later on.
* Progress towards basic CSS2 support [Q3'23-Q4'23]
  * Servo's layout engine still lacks some basic CSS2 features. We have plans to work into improving support for CSS layout in the Servo focusing in a few WPT CSS2 folders. This would include work in floats, `vertical-align`, `text-align: justify`, etc.
* Explore Android support [Q3'23-Q4'23]
  * Servo has already experimented with Android platform support, we want to look further into this to see if we can make Android one of the default platforms for Servo (in addition to Linux, Mac and Windows).
* Embeddable web engine experiments (e.g. Tauri) [Q3'23-Q4'23]
  * Servo aims to be an embeddable web rendering engine, we want to check the possibilities on this regard looking to have some kind of Servo demo running in some embedded devices (maybe looking into some existent project like Tauri and how to integrate Servo there). The plan is to switch to a C API by default and include a Rust wrapper that allows embedding Servo easily in other applications.
* Demos [Q3'23-Q4'23]
  * Look into crafting some demos of Servo that can be showcased in different events, talks and public communications.
* Identify main areas of work to focus layout efforst in 2024 [Q4'23]
  * Analyze existings apps and potential use cases to identify gaps in Servo layout that should be prioritized in 2024.
* Project maintenance and outreach [Q1'24-Q2'24]
  * Carry on the work around maintenance, community, governance and outreach efforts.
* Improve CSS support [Q1'24-Q2'24]
  * This would focus in the areas of work identfieid in the previous task.
* Complete Android support [Q1'24-Q2'24]
  * After a first exploratory phase to bring back Servo to Android, we aim to complete the worwk to have full Android support.
