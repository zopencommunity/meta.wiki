# Jan 18, 2024

Attendees: Igor, Mike, Lionel, Erik (mfsysprog), Joon, Vignesh

# Agenda

* Happy new year!
* Upcoming Guild Meetings
  * APAC: Jan. 23 (7am EST)
  * Americas/Europe: Feb. 7 (11am EST)
* What we're working on?
  * Evangelism:
    * Logo (identity)
    * LinkedIn Group?
    * Testimonials/Success Stories
    * Make z/OS a first class platform by providing real zHW
    * Social media?
  * Collecting z/OS Open Tools usage
  * Package manager improvements (local installs)
  * V8/gn/depot_tools
  * zoslib
  * currency
  * Upstreaming (Git)
* Tools to consider for 2024:
<img width="633" alt="image" src="https://github.com/ZOSOpenTools/meta/assets/39890068/7a868d75-0c50-4170-a338-d0d32196aba5">

* Tools/Libraries being worked on:
  * tmux (Igor)
  * Boost (giridhar)
  * Terraform (Pradeep)
  * ccache (Sean)
  * gitlab (Joon)
  * caddy (Joon)
  * neofetch (Anthony)
  * z/OS Tools and Toys (Anthony)
  * Prometheus (zhilong)

# Technical discussions
## Git's handling of UTF-8 encoded files
* z/OS Open Tools Git:
  * Currently tags UTF-8 files as ASCII ISO8859-1 (819)
  * Pros:
    * Works with ebcdic programs (like cat): 819 tagged files get auto-converted for EBCDIC programs with AUTOCVT=ON
    * Does not require setting AUTOCVT=ALL
  * Cons:
    * Violates principle of least surprise - The file tag and encoded contents are not matching
    * Some chars like ¬ have a different encoding in UTF-8 vs 819.
* Rocket's Git
  * Currents tags UTF-8 files as UTF8 (1208)
  * Pros:
    * Encoding contents and file tag match. More intuitive
  * Cons:
    * UTF8 tagged files do not get auto-converted to EBCDIC for ebcdic programs (in AUTOCVT=ON)
    * Requires AUTOCVT=ALL which is not widely used



# Jan 11, 2024

Attendees: Igor, Mike, Lionel, Erik (mfsysprog), Joon, Vignesh

Recording: [Igor Todorovski's Personal Room-20240111 1600-1](https://ibm.webex.com/ibm/ldr.php?RCID=e9253c4a982c5d8b2581d759669323f1)	mFn62EHp

# Agenda

* Happy new year!
* Dev Meetings Purpose
  * Facilitate better communication, discuss and address contentious topics, get feedback on development activities, and steer the direction of z/OS Open Tools.
* Intros
* Upcoming Guild Meetings
  * APAC: Jan. 23 (7am EST)
  * Americas/Europe: Feb. 7 (11am EST)
* What we're working on?
  * Evangelism:
    * Logo (identity)
    * LinkedIn Group?
    * Testimonials/Success Stories
    * Make z/OS a first class platform by providing real zHW
    * Social media?
  * Collecting z/OS Open Tools usage
  * Package manager improvements (local installs)
  * V8/gn/depot_tools
  * zoslib
  * currency
  * Upstreaming (Git)
* Tools to consider for 2024:
<img width="633" alt="image" src="https://github.com/ZOSOpenTools/meta/assets/39890068/7a868d75-0c50-4170-a338-d0d32196aba5">

* Tools/Libraries being worked on:
  * tmux (Igor)
  * Boost (giridhar)
  * Terraform (Pradeep)
  * ccache (Sean)
  * gitlab (Joon)
  * caddy (Joon)
  * neofetch (Anthony)
  * z/OS Tools and Toys (Anthony)
  * Prometheus (zhilong)

# Technical discussions
## Git's handling of UTF-8 encoded files
* z/OS Open Tools Git:
  * Currently tags UTF-8 files as ASCII ISO8859-1 (819)
  * Pros:
    * Works with ebcdic programs (like cat): 819 tagged files get auto-converted for EBCDIC programs with AUTOCVT=ON
    * Does not require setting AUTOCVT=ALL
  * Cons:
    * Violates principle of least surprise - The file tag and encoded contents are not matching
    * Some chars like ¬ have a different encoding in UTF-8 vs 819.
* Rocket's Git
  * Currents tags UTF-8 files as UTF8 (1208)
  * Pros:
    * Encoding contents and file tag match. More intuitive
  * Cons:
    * UTF8 tagged files do not get auto-converted to EBCDIC for ebcdic programs (in AUTOCVT=ON)
    * Requires AUTOCVT=ALL which is not widely used

