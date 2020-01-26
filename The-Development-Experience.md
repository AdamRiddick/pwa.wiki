# The Development Experience

As the learning project uses a microservice architecture ([See: Architecture](https://github.com/AdamRiddick/pwa/wiki/Architecture)) it can become quite painful to spin-up instances of each service in order to test the full range of the applications capabilities. 

To prevent this, build tooling and containers can be used to ease the pain of building the multiple parts ready to be ran. 

## Running the application

Currently, as the application contains only a single project serving a progressive web app, the application can be ran from the command line from the `proxy` folder but using the command;

`dotnet run`

## Building individual projects

### Proxy
From `/proxy` run:

`dotnet run`

### PWA
From `/proxy/wwwroot/src` run:

`webpack --env.mode development --env.presets serviceworker --watch`