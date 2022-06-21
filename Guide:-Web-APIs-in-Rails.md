In this tutorial, we'll walk through creating an API within a Rails application.

## Prerequisites

We assume that you have a general understanding of the following:

- Ruby on Rails
- OpenAPI (aka Swagger)
- Sorbet (static typing for Ruby)
- Tools such as Postman
- Basketry

We also assume the following:

- An existing Rails application
- You have an OpenAPI v2.0 doc for the API you'll be creating
- All API methods return "envelopes" that define an `errors` array. (Consider using the [`response-envelope`](https://github.com/basketry/rules#response-envelopes) rule.)

Rails prefers convention over configuration. In most cases, the following architecture adheres to Rails-idiomatic conventions; however, note that there are times when it diverges out of necessity. For this reason, don’t use Basketry to build simple Rails applications — the unconventional patterns will likely not be worth it. The patterns described here offer something else as a tradeoff: explicit, machine-readable, language and tech-stack agnostic APIs between applications. For large Rails applications maintained by multiple teams within a larger Service-Oriented environment, explicit service boundaries generally provide more value than strict, application-scoped conventions.

So, you probably don’t need to generate your routes and controllers with Basketry, but if you do, read on!

## Game plan

![game-plan](https://user-images.githubusercontent.com/4925067/174686723-e3d8a381-ca15-44ca-90fd-c2471437e9c2.png)

The top flow is a typical existing Rails app. HTTP traffic is routed to the standard MVC pattern.

The bottom flow demonstrates routing traffic to our service implementations using generated routes, controllers, and interfaces. The generated code is designed to peacefully coexist with an existing Rails application in a (mostly) Ruby-idiomatic way.

This additional flow allows us to generate code from an OpenAPI doc that builds (almost) everything for us except for the service implementations.

The steps we'll take are:

1. Configure Basketry
1. Generate Sorbet interfaces and types
1. Create a service locator
1. Generate routes and ActionControllers
1. Create a base controller
1. Draw routes from the main `routes.rb` file
1. Provide concrete implementations

Let's get started! 🧺

## 1. Configure Basketry

First, create a [Basketry config file](https://github.com/basketry/basketry/wiki/Config-Files) to the root of your project.

```json
// basketry.config.json

{
  "source": "swagger.json",
  "parser": "@basketry/swagger-2",
  "rules": ["@basketry/rules/lib/response-envelope"],
  "generators": []
}
```

The `source` is the path to your OpenAPI doc and we're using the `@basketry/swagger-2` parser to pull that doc into the pipeline. The [`response-envelope`](https://github.com/basketry/rules#response-envelopes) rule requires that all methods return envelope objects that define both an `errors` array and some sort of payload property.

## 2. Generate types

Next, we'll add and configure a generator to create the Sorbet interfaces, structs, and enums used by our API.

Add the `@basketry/sorbet` generator and set the sub-folder to `app/lib`:

```json
// basketry.config.json

{
  ...
  "generators": [{
    "generator": "@basketry/sorbet",
    "options": { "basketry": { "subFolder": "app/lib" } }
  }],
  "options": {
    "sorbet": {
      "typesModule": "types",
      "enumsModule": "enums"
    }
  }
}
```

Run the Basketry CLI and you'll see the following generated code:

```
my_project/
├─ app/
│  ├─ lib/
│  │  ├─ petstore/
│  │  │  ├─ v1/
│  │  │  │  ├─ enums/
│  │  │  │  │  ├─ order_type.rb
│  │  │  │  ├─ types/
│  │  │  │  │  ├─ order.rb
│  │  │  │  │  ├─ pet.rb
│  │  │  │  │  ├─ user.rb
│  │  │  │  ├─ utils/
│  │  │  │  │  ├─ service_locator.rb
│  │  │  │  ├─ pet_service.rb
│  │  │  │  ├─ store_service.rb
│  │  │  │  ├─ user_service.rb
├─ .gitattributes
├─ basketry.config.json
├─ petstore.json
```

The service interfaces in `app/lib` define all of the stuff that our API can do. Later, the ActionControllers that we'll generate will use those interfaces to fulfill HTTP requests. Separating our hand-written implementations from the interfaces allows generated code to respond to requests with our custom logic.

## 3. Create a service locator

By definition, the interfaces that we created in the previous step don't do anything—they're just interfaces. We'll need a concrete implementation of each interface for our application to respond to HTTP traffic. But we need to do this in such a way that our generated and hand-written code can work together without conflict. We'll be using the "service locator" pattern to do this.

A "service locator" is a software pattern that provides an implementation for a given interface without divulging any specifics. Barbara Liskov's Substitution Principle reminds us that _any_ implementation can be used. More importantly (especially as we consider the complexity of maintaining large projects over time), any implementation can be _replaced_ at any time as long as it is substituted with another valid implementation. For this reason, _only_ the service locator should know about concrete implementations—all consumers should only know about interfaces and their methods definitions.

Let's stub out a simple service locator class, and then see how we end up using it later in the project.

You'll notice a generated `utils/service_locator.rb` file. This interface defines a service locator that can be used to get concrete implementations of the other interfaces in this service. Later, our generated controllers will need to use this service locator, so let's create an implementation. It doesn't matter _where_ we put it, but let's create a `service_locator.rb` file beside our other service interface files:

```
my_project/
├─ app/
│  ├─ lib/
│  │  ├─ petstore/
│  │  │  ├─ v1/
...
│  │  │  │  ├─ utils/
│  │  │  │  │  ├─ service_locator.rb  <-- generated file (interface)
│  │  │  │  ├─ pet_service.rb
│  │  │  │  ├─ service_locator.rb  <-- the file we created (concrete class)
│  │  │  │  ├─ store_service.rb
│  │  │  │  ├─ user_service.rb
...
```

The generated interface file also contains a template for creating our service locator. Go ahead and copy/paste that boilerplate into your actual class. You'll notice that each method in the template just raises a `NotImplementatedError`. This is fine for now—we'll come back to that at the end.

## 4. Generate Routes and ActionControllers

Next, we'll add and configure a generator to create the routes and controllers that get incoming HTTP traffic to our interfaces.

Add the `@basketry/rails` generator and set the base controller to `BaseController`:

```json
// basketry.config.json

{
  ...
  "generators": [
    ...
    {
      "generator": "@basketry/rails",
      "options": { "sorbet": { "baseController": "BaseController"} }
    }
  ],
  ...
}
```

Run the Basketry CLI and you'll see the following generated code:

```
my_project/
├─ app/
│  ├─ controllers/
│  │  ├─ petstore/
│  │  │  ├─ v1/
│  │  │  │  ├─ base_controller_interface.rb
│  │  │  │  ├─ controller_helpers.rb
│  │  │  │  ├─ pets_controller.rb
│  │  │  │  ├─ stores_controller.rb
│  │  │  │  ├─ users_controller.rb
│  ├─ lib/
...
│  ├─ config/
│  │  ├─ petstore/
│  │  │  ├─ petstore_v1.rb
...
```

At this point, we have generated routes and controllers, but the generated controllers inherit from a controller that doesn't yet exist, so let's create that now.

## 5. Create a base controller

The generator provided us with an _interface_ for our base controller but intentionally does not generate a file with a concrete controller class. The reason for this is to prevent the hand-written code from being overwritten if and when the generator is re-run. Similar to the service locator interface file, `base_controller_interface.rb` provides us with a stubbed implementation of a base controller class. Copy/paste that stub into `base_controller.rb`:

```ruby
module Petstore::V1
  class BaseController < ApplicationController
    extend T::Sig

    include Petstore::V1::BaseControllerInterface # implements the generated base controller interface

    sig { override.returns(Petstore::V1::Utils::ServiceLocator) }
    def services
      Petstore::V1::ServiceLocator.new # return an instance of our concrete service locator class
    end

    sig { override.params(errors: T::Array[T.untyped]).returns(T.nilable(Integer)) }
    def status_code(errors)
      # TODO: return specific status codes based on errors
      nil
    end
  end
end
```

By inheriting from this base controller class, all generated classes now have access to a service locator and thus access to our hand-written implementations.

The service's Intermediate Representation defines a default success status code. The `status_code` method accepts any errors and returns a non-success status code to return instead. (Note that the `response-envelopes` rule automatically enforces the presence of an error array in each method's return type, which is why we have included it in this guide.)

## 6. Draw routes

Use the `draw` macro to add the generated routes to your application's main `routes.rb` file:

```ruby
# config/routes.rb

Rails.application.routes.draw do
  # Other application routes exist here

  draw(:petstore_v1) # Draws generated routes located in `config/routes/petstore_v1.rb`
end
```

Read the [official docs](https://edgeguides.rubyonrails.org/routing.html#breaking-up-very-large-route-file-into-multiple-small-ones) to better understand the methodology (and risks) of breaking up a route file into multiple small ones.

(Note that the docs clearly state "Don't use [multiple route files] unless you really need them." In this case, using the separate route file allows the API's route file to be deleted and regenerated at any time without impacting the `config/routes.rb`.)

## 7. Provide concrete implementations

Now all that is left is implementing your services and exposing them via the service locator. For each generated service interface, create a class that implements the interface. These implementations could be backed by ActiveRecord; however, you are also free to build implementations with raw SQL or calls to other first- and third-party APIs. Most importantly, those implementations may be substituted at any time without impacting existing API consumers or the generated code within this part of your application.

Once your service classes have been implemented, update your service locator (your class, not the generated interface) to return an instance of each service class.

## Wrap up

At this point, let's walk through what happens when the Rails app receives an HTTP request:

1. The router matches the route based on the routes drawn from `config/routes/petstore_v1.rb`
1. The matched route directs execution to the specified ActionController and method
1. Any auth concerns are evaluated as part of the base controller class(es)
1. The controller method gets an instance of a service implementation via the service locator
1. The controller parses all of the method parameters from the HTTP request and passes them to the service method
1. The service method executes and returns a result
1. The controller method creates an HTTP response from the result and returns it with the appropriate status code.

## Safe Evolution

As your API evolves, update your service definition, and then rerun the Basketry CLI. The generated interfaces and controllers will be overwritten with the latest version. If the existing implementations of your services or controllers are out of date, Sorbet will provide compilation warnings.

The steps for maintaining your API are now:

1. Update the service definition
1. Run the Basketry CLI
1. Fix any Sorbet compilation errors by updating service implementations

Basketry generates code, but more importantly, it guarantees that the "RESTful" APIs within your rails application conform to the machine-readable service definition. The opens the door for a world of possibilities from generating API clients and documentation, facilitating API governance, and enabling breaking-change detection and prevention.
