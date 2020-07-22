# Running a Server

Run the main() in 
[src/main/kotlin/ContentServer.kt](../blob/master/src/main/kotlin/ContentServer.kt#L5) 
to view your ReadingBat content.

Running with redis enabled is optional. It is unnecessary for creating content, but 
highly advisable in production. 

The server can be run in two modes: development and production.

## Development Mode

Development mode allows you to edit content and see the updates in the browser without
restarting the server.

Enable development mode by uncommenting the **ktor.deployment.watch** variable in [application.conf](../blob/master/src/main/resources/application.conf#L31).

Run the server in development mode with:

1) Run the server with: `make run` in a terminal window. Alternatively, you can run the *main()* in 
[ContentServer.kt](../blob/master/src/main/kotlin/ContentServer.kt#L5) from your IDE.

2) Compile the code continuously with: `make cc` in a different terminal window. This step is optional.
Without it, you will have to restart the server after changes to the content description file. 

3) View your content at http://0.0.0.0:8080

## Production Mode

Production mode will cache challenges and parse them only once. 

Enable production mode by commenting out the **ktor.deployment.watch** variable in [application.conf](../blob/master/src/main/resources/application.conf#L31).

Create an uberjar with: `make uberjar`

Run the server in production with: `java -jar build/libs/server.jar`

## Deployment Options

There are numerous deployment hosting options including: docker, Heroku, gitpod.io
