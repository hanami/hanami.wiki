**This is the default Hanami architecture.**
When your are to start a new project use it.

The core of this architecture lives in `lib/`, where developers should build features **independently from the delivery mechanism**.

Imagine you are building a personal finance application, and you have a feature called _"register expense"_. This functionality involves `Money` and `Expense` Ruby objects and the need of persisting data into a database. You can have those classes living in `lib/pocket/money.rb` and `lib/pocket/expense.rb` and use [Hanami::Model](https://github.com/hanami/model) to persist them.

It has few but important advantages:

* **Code reusability.** You can register an expense from the Web UI or from a JSON API, which can be different Hanami _slices_ or simple Rack based apps.
* **Decoupled components.** The core of your application depends only on a few gems and it doesn't need to worry about the Web/HTTP/Console/Background jobs.
* **Applications are built like a gem**, this ease the process of package them and share between projects, without the need of carry on a lot of dependencies.

Multiple Hanami applications are located under the `apps/` directory.


When a project is new, to move fast, a team wants to ship a single deliverable in production.
Once the code grows, they may want to decide to extract microservices. However, this isn't always possible or easy, because of the high coupling between components.

Hanami comes to the rescue, by helping teams to build products with _slices_.
A _slice_ is a web application that serves for a single purpose: user facing application, administration backend, JSON API, dashboard for profiling etc. To make a Rails analogy, it's kinda equivalent to an _engine_. The only difference is that a _slice_ is a self contained Rack application that can be easily extracted.

Here's the name _**container**_: a Hanami _"shell"_ that can run multiple micro applications in the same process.

```shell
% hanami new pocket --arch=container
% hanami new pocket # --arch=container is the default
```