
* 3D Agent
* Text to speech with lipsync
* Ordinary user install
* Modes
    * Experiment (e.g. Pretest - Tutor - Posttest; Tutor topic is not selectable)
    * Demo (Tutor only, shortened content, jumping around)
    * Regular use (as a student might; some control over topic selection; possible reporting for teacher/parent)
* Everything unit testable
* Everything must accept state object
* Everything must be "jumpable" so elements can be isolated
* Every GUI page must have a "report bug" that wraps up page and state object into bug report
* Domain model/ped model does not include runtime information; at runtime these are "wrapped" with relevant information (e.g. datetime and mastery)

