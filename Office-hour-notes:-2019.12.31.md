## Introductions

  - AB Adam Bliss [@abliss](https://github.com/abliss)
      - SW Eng
      - interested in sandstorm's support for decentralization
      - a few months of time available
  - DC [@dckc](https://github.com/dckc) (see below)
  - LC - Lyre C. [@CaptainCalliope](https://github.com/CaptainCalliope)
      - saw indigogo campaign
      - been doing tech security work for activisits, non-profits; esp. those targeted by the state
          - working out of Boston
      - mostly non-technical work: workshops, threat-modelling
      - frustrated with lack of good tools
          - signal - yay!
          - everything else needs to be rewritten for decentralization
      - did some work with Mozilla
      - ... code for Boston (code for America)
      - favorite thing: facilitating teamwork
      - object capabilities brought me back here
  - Jacob Weisz [@ocdtrekkie](https://github.com/ocdtrekkie)
      - interested / running since alpha
      - was griping on G+ about a security model for installing apps and Kenton said "I'm working on that"
      - hobby programmer; VB .NET / PHP
      - day job: IT for a municipality; heavily Windows
  - Daniel Krol
  - C crab (AMS)
      - using sandstorm since 2017 - rocket.chat, wikis, ...
      - played with packaging apps
      - updating gitweb app
  - Ian Denhardt [@zenhack](https://github.com/zenhack)
      - found out through asheesh
      - done quite a bit of work at the core level
      - ported an IRC bouncer
      - developed docker-spk
      - have PR out for cron API


---

### Hi, I'm Dan Connolly

   - blog: [madmode.com](https://www.madmode.com/)
     - [My Capability Security 2017 Wish-List](https://www.madmode.com/2017/ocap-wish-list.html)
   - github: [dckc](https://github.com/dckc)
       - [dckc/awesome-ocap](https://github.com/dckc/awesome-ocap)
   - Day job: clinical data warehouse - [KUMC Medical Informatics](http://www.kumc.edu/miea/medical-informatics.html)
   - side gig: [porting Agoric smart contract SDK to xs microcontroller JS engine](https://github.com/Agoric/agoric-sdk/issues/47)
   - formerly: [W3C 1995-2010](https://www.w3.org/People/Connolly/)
   - Timezone: `America/Chicago`

---

### Tim McCormack

_chatted with DC before 1630Z_

 - self-hosted
 - interested in supporting maintenance: [Dec 9 to sandstorm-dev](https://groups.google.com/d/msg/sandstorm-dev/cVPH014H2iY/qzgYazUjAwAJ)
 - interested in Jitsi :)
 - TZ: `America/New_York`

---

## IRC Bouncer

DC: works?

ID: somewhat unrelaible; using matrix bridge


---
## backups

 - tarsnap (Tim Mc)
 - NAS
     - stop and sync
         - https://docs.sandstorm.io/en/latest/administering/backups/
         - slow
 - filesystem with snapshots (ZFS) could help

---
## Docs maintenance, organization

  - wiki?
      - esp. for stuff like backups where sandstorm doesn't natively support it and users know better than core devs what works for them
      - dogfood? we're not there yet
      - github wiki +1 +1
          - it does exist: https://github.com/sandstorm-io/sandstorm/wiki
          - **DC interested to give it a try**
  - get KV out of critical path for doc PRs?
      - mkdocs
      - JW interested to help

---
## Cron PR

ref [pull/3172](https://github.com/sandstorm-io/sandstorm/pull/3172)

- some test work could be useful
- **Adam offers to try to run the test suite by Fri**

---

## Funding Brainstorm

- Questions:
    -  How do we collect money?
    -  How do we allocate money?
- Tools and models
    - Bounties: [bounty board redux](https://ocdhost.sandcats.io:6080/shared/pBAvwZiB8DRZGpSzG_bMLD3MfwJSuMUTM4Zb0t2wPdo)
     - Monthly support
         - Github Sponsors (individual focused)
         - Patreon (individual focused)
         - Open Collective (Project focused)
           - [Open Source Collective 501(c)(6)](https://opencollective.com/opensource)
           - Bottleneck: Someone in the Sandstorm organization on github needs to set it up.
   - [quadratic voting](https://en.wikipedia.org/wiki/Quadratic_voting)?



### Sandstorm for Independent Web Dev, ecosystem funding

 - donate button for apps
     - things are different now; now is a better time?
     - payment processor?
         - github sponsorship or
         - FUNDING.md / DONATE.md convention
         - manifest thingy +1 +1
             - a la keybase integration
         - a link.
             - UX - minimum friction
             - can we evolve to something more integrated?
             - yes, using a union
 - address limited motivation for updates?
     - e.g. firefly 3
 - funding packager vs. funding original app


### Corporate Sponsorships

  - Adam: worked at a place that had on-premise needs
  - suspect a donation would be easier to get thru $ENTERPRISE than sales contract
  - an organization with good governance could attract considerable corporate sponsorship
  - LC: this is a feature of the open collective model
      - e.g. Samsung Labs funds things via the open collective
  - Perkeep used open collective for a long time
  - Open Source Collective 501(c)(6)
      - c(6)? how is that different from c(3)? none of us knows
          - [Nonprofit Law Blog: 'Comparing 501(c)(3) vs. 501(c)(6) for Nonprofit Startups'
](http://www.nonprofitlawblog.com/comparing-501c3-vs-501c6-for-nonprofit-startups/)
      - c(3) is a well-trodden path thru $ENTERPRISE
  - Software Freedom Conservancy, Inc. is a 501(c)(3) 
      - **Ian offers to ask around about process for sponsoring sandstorm**

---

## Weekend session w/Kenton

  - organizer?
      - **JW offers to ask Kenton about 1p Dec 5**
      - **LC offers to do some organization**
      - stay tuned to sandstorm-dev , #sandstorm IRC
  - time?
      - Jan 5: +1, +1
          - 1pm Chicago +1, +1 +1
  - place?
      - jitsi? +1
      - dial-in is useful
  - agenda?
      - Cron PR? (see above)
      - Open Collective
      - docs, web site updates delegation
      - automation github -> web site

---
## Not discussed

---

### Blog fodder? (not discussed)

  - what's new in core dev?
  - testamonials?


---

### nix + sandstorm (not discussed)

from [my ocaps wish-list](https://www.madmode.com/2017/ocap-wish-list.html):

[nix + sandstorm = <3](https://gist.github.com/dckc/2e6b5c8029246ab38c16e254fc3d3f4d)
