# Architecture

The learning project implements a microservices architecture to arrange the application as a collection of loosely coupled services. In a microservices architecture, services are fine-grained and the protocols are lightweight.

## Benefits

The benefits of this architecture are;

* Compartmentalization

As domains are isolated, microservice architecture offer a greater robustness over traditional monolith applications. If one component fails, the rest of the services will still be operational - This also means engineers can deploy services without the entire applications ecosystem being impacted.

The architecture also supports modernization in a much easier way than a monolith - individual services can be modernized without impacting the others, as its easy for multiple technologies to work together within this architecture.

* Scalability

The smaller the components, the easier it is to scale and scaling can be handled on an individual component basis. 

* Simplicity, which increases Productivity

The interactions between services can be the most complex part of a microservices architecture, but this can be looked up on a service itself. And individual services can be documented and understood standalone, which increases the simplicity of the architecture over traditional architectures.

The services work independently, so an engineer only needs to make changes to, test and deploy an individual component - this leads to faster application delivery.

> Any increase in simplicity, is an increase in productivity.

The isolation of services also breeds better development techniques and reduces code smells.

* Flexible

This architecture allows engineers to choose the right tools for each individual service, and also to incorporate updated technologies in new services without the need to modernize every other service in the application. 

## Cons

* More Up-Front Work
Its much easier to bundle a lot of work quickly into a monolithic application - It may not look nice, or scale well, but the up-front development is faster. This is something to consider when deciding on a micro-services architecture.

* Engineers must be ready for independence

While the microservice architecture offers opportunities for increased productivity and tool selection, those working in the architecture must be ready to work in multiple languages, frameworks and on multiple platforms. This can paralyze teams who are not prepared.

* Everyone Must Understand The Architecture

Developers can tend to specialize in the areas of a codebase they spend the most time, its only natural. With a microservices architecture, to be sure that the benefits are being reaped, each and every engineer must be fully aware of not only the approach but be in a position where they can successfully design and add new service sections, without adding any overhead or beginning to grow services to cover other domains (I.e. monoliths within a microservice architecture).

## Why it fits

Our industry is nothing if not constantly changing - which is the purpose of this project. The flexibility that a microservice architecture allows is perfect for this project, as new services can be added using new technologies and concepts that don't require any of the current domains to work - nor do they need to know what they look like under the cover.