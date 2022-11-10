please read the following guide or tutorial first.

1. Apply for iservice account
1. [Create VM by himself with Tutorial](https://man.twcc.ai/@twccdocs/doc-vcs-main-zh)
1. [VS code installation](https://code.visualstudio.com/download)
1. ssh remote configuration
   * [Step by Step](https://code.visualstudio.com/docs/remote/ssh)
   * [Choose one of plugin to install](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh-edit)
1. [git clone this project](https://git-scm.com/doc)
1. [nodejs installation](https://nodejs.org/zh-tw/download/)
   * [step by step reference](https://kinsta.com/blog/how-to-install-node-js/) (version change to `16.x` )
1. [yarn installation](https://classic.yarnpkg.com/lang/en/docs/install/#windows-stable)
1. ```cd <folder in step 5>/doc-zh or /doc-en```
1. ```yarn```
1. ```yarn start```
1. [expose yours vm 3000 port by configure security group](https://man.twcc.ai/@twccdocs/doc-vcs-main-zh/https%3A%2F%2Fman.twcc.ai%2F%40twccdocs%2Fguide-vcs-sg-zh) (port: `3000 ~ 3000` ; CIDR: `0.0.0.0/0` )
1. Connect to your docusaurus: http://`vcs_public_ip`:3000
1. (optional) Install [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint) to preview markdown doc