- [git](#git)
- [javascript](#javascript)
- [C/C++](#cc)

# git
## Tutorials
- [basics](https://git-scm.com/docs/gittutorial)
  - short tutorial showing common commands
- [official guide](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
  - more in depth, but quite good
- [cheat sheet](https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf)

## Addendums
- [git flow](http://nvie.com/posts/a-successful-git-branching-model/)
  - git workflow model which we loosely follow

## Caveats
- Which repo URL to use?
  - [github-ref](https://help.github.com/articles/which-remote-url-should-i-use/)
  - https:
    - github preferred method
    - for old versions of git (\<1.7.1) https needs the format `git clone https://<username>@github.com/<repo-owner>/<repo>.git`
  - ssh style:
    - use `git clone ssh://github.com/<repo-owner>/<repo>.git` 
    - you need to add your key to the repo authorized keys, see [guide](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

# javascript
## Guides
- [getting started](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics)
- [plotly examples](https://plot.ly/javascript/#basic-charts)
- [d3 intro](https://d3js.org/)

## Library References
- [plotly](https://plot.ly/javascript/reference/)
- [d3](https://github.com/d3/d3/blob/master/API.md)
- [node](https://nodejs.org/en/docs/)
  - We don't use this yet, but it is part of the DQM codebase

# C/C++
## Guides
- [ROOT](https://root.cern.ch/root/htmldoc/guides/primer/ROOTPrimer.html)
- [art](https://cdcvs.fnal.gov/redmine/projects/g-2/wiki/GettingStarted)

## References
- MIDAS 
  - [wiki](https://midas.triumf.ca/MidasWiki/index.php/Midas_documentation)
  - [API](http://ladd00.triumf.ca/~daqweb/doc/midas-devel/html/modules.html)