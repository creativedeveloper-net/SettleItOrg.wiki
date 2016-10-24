# Instructions for Ubuntu 16.04
## Download project
`git clone https://github.com/SettleIt/SettleItOrg.git`
## Download .NET Core
[https://www.microsoft.com/net/core#ubuntu](https://www.microsoft.com/net/core#ubuntu)
## Download node packages
`cd SettleItOrg/SettleItOrg`

`npm install`
## Download webpack
`npm install -g webpack`
## Buidl dist files
`webpack --config webpack.config.vendor.js`
## Restore the dependencies and tools of a project
`dotnet restore`
## Run project
`dotnet run`

***
## Other helpful links
[http://blog.stevensanderson.com/2016/05/02/angular2-react-knockout-apps-on-aspnet-core/](http://blog.stevensanderson.com/2016/05/02/angular2-react-knockout-apps-on-aspnet-core/)
[http://blog.stevensanderson.com/2016/10/04/angular2-template-for-visual-studio/#now-lets-deploy](http://blog.stevensanderson.com/2016/10/04/angular2-template-for-visual-studio/#now-lets-deploy)



