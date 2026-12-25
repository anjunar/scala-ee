# Scala EE

Thirteen libraries that bring the concepts of Jakarta EE to Scala 3: dependency injection, validation, JSON, REST, an
HTTP server, persistence, transactions, security, mail, WebSocket and a user interface. They run on the JVM, in
GraalVM native images and on Node.js, and most of them in the browser too.

Each library works on its own. Used together, they share one model: the class the server validates and sends as JSON is
the class the form in the browser is bound to.

**[Quickstart](https://docs.anjunar.com/en/start/quickstart)** ·
**[New: Scala EE Remote](#new-scala-ee-remote-pages-that-live-on-the-server)** ·
**[Documentation](https://docs.anjunar.com/en)** ·
**[Tutorial](https://docs.anjunar.com/en/tutorial)** ·
**[Questions](https://github.com/anjunar/scala-ee/discussions)**

This repository is the way in. The code is in one repository per library, [listed below](#the-libraries).

## New: Scala EE Remote, pages that live on the server

[![Two browsers show the same list of tasks. Ada added one: a handler on the server saved it, and both browsers show it.](docs/scala-ee-remote.png)](https://github.com/anjunar/scala-ee-remote)

With [Scala EE Remote](https://github.com/anjunar/scala-ee-remote) a page's components, its handlers and its data stay
on the server, next to the database, and the browser only shows the page. The application is one project for the JVM: no
Scala.js, no REST interface for its own pages, no JSON. This is what such a page shows, and `count` never leaves the server:

```scala
final class Counter extends ElementComponent:
  val tagName = "main"

  private val count = Property(0)

  override def compose(): Unit =
    render(this) {
      paragraph { text(count.map(_.toString)) {} }
      button("One more") {
        on("click") { _ => count.set(count.get + 1) }
      }
    }
```

The first answer is ordinary HTML. The browser loads one ready-made program of 15 KB, an open page with a list takes 100 KiB of
the server's memory, one that nobody uses takes none, and an interrupted connection loses nothing. It is a preview, on Maven
Central:

```scala
libraryDependencies += "com.anjunar" %% "scala-ee-remote" % "0.10.1"
```

**[Read the guide](https://github.com/anjunar/scala-ee-docs/blob/master/content/en/guides/ui/remote.md)** ·
**[A whole application](https://github.com/anjunar/scala-ee-docs/tree/master/examples/ui-remote)** ·
**[scala-ee-remote](https://github.com/anjunar/scala-ee-remote)**

## What it looks like

The model and the REST contract are compiled for the server and for the browser:

```scala
@reflect
class Task:

  @NotBlank
  @Size(max = 80)
  val title = Property("")

  val done = Property(false)
```

```scala
@Path("/tasks")
trait TasksApi:

  @GET
  @Produces("application/json")
  def list(): Future[Seq[Task]]

  @POST
  @Consumes("application/json")
  @Produces("application/json")
  def add(task: Task): Future[Task]
```

The server implements the contract. CDI creates the resource and passes the store to its constructor:

```scala
class TasksResource(store: TaskStore) extends TasksApi:

  override def list(): Future[Seq[Task]] = Future.successful(store.all)

  override def add(task: Task): Future[Task] = Future.successful(store.add(task))
```

The page binds a form to the same class and calls the same trait. An empty title is refused while the user types, and
again on the server:

```scala
val draft = new Task
form(draft) { mounted ?=>
  val title = input(_.title) { placeholder = "What needs doing?" }
  button("Add") { buttonType("submit") }
  paragraph { text(title.messages.map(_.mkString(" "))) {} }

  on("submit") { _ =>
    if mounted.validate() then
      val task = new Task
      task.title.set(draft.title.get)
      tasks(_.add(task)).foreach { saved =>
        shown.add(saved)
        draft.title.set("")
        mounted.resetInteractionState()
      }
  }
}
```

These are excerpts without their imports. The
[quickstart](https://docs.anjunar.com/en/start/quickstart) has every file in full.

## Try it

With JDK 25 and [sbt](https://www.scala-sbt.org/download/) installed:

```sh
sbt new anjunar/scala-ee.g8 --name=tasks
cd tasks
sbt "client/fastLinkJS; server/run"
```

Then open http://localhost:8080. The project contains the application above and a test that calls it through the
contract, without starting a server. The build prints a warning `C301` about `@Path` on the contract; it is harmless.

## The libraries

| Library | What it does | In Jakarta EE |
|---|---|---|
| [Reflection](https://github.com/anjunar/scala-ee-reflection) | Describes classes, annotations and types at build time and generates proxies. The other libraries read these descriptions. | `java.lang.reflect`, class path scanning |
| [Property](https://github.com/anjunar/scala-ee-property) | Observable values, lists, sets and maps, with derived values and two-way bindings | JavaBeans properties |
| [CDI](https://github.com/anjunar/scala-ee-cdi) | Dependency injection: scopes, producers, events, interceptors, decorators | CDI |
| [Validation](https://github.com/anjunar/scala-ee-validation) | Constraints as annotations, with groups and cascading | Validation |
| [JSON Mapper](https://github.com/anjunar/scala-ee-json-mapper) | JSON to objects and back, into new or existing objects, with all errors of a document at once | JSON Binding, JSON Processing |
| [Servlet](https://github.com/anjunar/scala-ee-servlet) | HTTP/1.1 server and servlet container | Servlet |
| [JAX-RS](https://github.com/anjunar/scala-ee-jax-rs) | REST server, and a typed client from the same trait | RESTful Web Services |
| [ORM](https://github.com/anjunar/scala-ee-orm) | Aggregates in PostgreSQL and SQLite, queries in Scala, migrations | Persistence |
| [Security](https://github.com/anjunar/scala-ee-security) | HTTP authentication mechanisms and identity stores | Security |
| [Mail](https://github.com/anjunar/scala-ee-mail) | Builds messages and sends them over SMTP | Mail |
| [Transaction](https://github.com/anjunar/scala-ee-transaction) | One transaction over a database, mail and a second database, finished after a crash | Transactions |
| [WebSocket](https://github.com/anjunar/scala-ee-websocket) | Server endpoints as annotated classes | WebSocket |
| [UI](https://github.com/anjunar/scala-ee-ui) | Components for web pages, rendered on the server and in the browser, and for JavaFX desktop applications | Faces |

Where each one runs:

| Library | JVM | Native image | Node.js | Browser |
|---|---|---|---|---|
| Reflection, Property, CDI, Validation, JSON Mapper | yes | yes | yes | yes |
| JAX-RS | yes | yes | yes | client |
| ORM | yes | yes | yes | with SQLite |
| Servlet, Security, WebSocket | yes | yes | yes | – |
| Mail, Transaction | yes | not verified | yes | – |
| UI | JavaFX | JavaFX | server-side rendering | yes |

Reflection and CDI are also published for Scala Native.

## How it works

Jakarta EE containers look at classes when the application starts: they scan the class path, call methods reflectively
and generate proxies as bytecode. Scala EE does this work in the build. An sbt plug-in reads the TASTy files the Scala
compiler writes and generates ordinary Scala code that describes the classes. This has two effects you will notice:

- **The same code runs on every platform.** Nothing depends on `java.lang.reflect`, so a native image needs no
  reachability metadata, and Scala.js can run a CDI container.
- **Wiring mistakes stop the build.** If a bean has a dependency that nothing provides, `sbt test` reports it before the
  application starts:

  ```text
  C201 error hello.Greeter(greeting): unsatisfied dependency: no bean has the type Greeting and the qualifiers @Default
  ```

[The decisions](https://docs.anjunar.com/en/background/decisions) explains the design, and
[The platforms](https://docs.anjunar.com/en/background/platforms) has the full measurements and caveats of one
PostgreSQL-backed application ([the tutorial blog](https://github.com/anjunar/scala-ee-blog-projekt)) compiled to all
three server targets on one machine (i7-14700KF, Windows 11):

| Metric | GraalVM Native Image | JVM (JDK 25 / Graal JIT) | Node.js (Wasm + JSPI) |
|---|---:|---:|---:|
| Ready after process start (DB schema verified) | **93 ms** | 911 ms | 453 ms |
| Resident memory after start | **35 MB** | 262 MB | 121 MB |
| Post list, 1 connection (median) | 0.54 ms | **0.45 ms** | 0.66 ms |
| Post list, 32 connections (req/s) | 12,929 | **36,618** | 2,214 |

## Before you choose it

- **It is new.** The first release was in December 2026, and there is one maintainer.
- **It is not an implementation of the Jakarta EE specifications.** The concepts and names are the same, the types are
  Scala's: `Option`, `Future`, Scala annotations. `jakarta.*` annotations are ignored. The project is not connected with
  the Eclipse Foundation.
- **Some things are missing.** There is no HTTP/2, and server-sent events come with [1.2](#what-comes-next). The ORM
  supports PostgreSQL and SQLite only. Security has no ready-made Basic, form or OIDC login, and Mail sends but does not
  receive.
  [Scala EE beside Jakarta EE](https://docs.anjunar.com/en/background/jakarta-ee) has the full list.
- **It needs** JDK 25, sbt 2.1 and Scala 3.9 or later.

The libraries are on Maven Central under `com.anjunar`. Their minor versions belong together: use 1.1.x of each. UI 1.4
and Transaction 1.2, its first release, work with them too.

## What comes next

1.2 arrives library by library. On Maven Central are:

- **`sbt dev`** ([scala-ee-dev](https://github.com/anjunar/scala-ee-dev) 1.2.0): one command that builds the application, starts its server, and
  reloads the page after a change. A second one, `bundle`, makes the browser's program small for production.
- **UI, by now at 1.4.0: pages as a contract.** The pages are a trait, a link is a call of its page, and a link to a page that is not there does
  not compile.
- **UI: pages rendered on the JVM** and in its native image, without Node.js.
- **[Transaction](https://github.com/anjunar/scala-ee-transaction) 1.2.0**, a new library: an order is saved
  and its mail goes out, or neither. The same holds for a second PostgreSQL database, and what a crash leaves half done
  is finished after the restart. [The guide](https://github.com/anjunar/scala-ee-docs/blob/master/content/en/guides/transaction/index.md)
  has the details.
- **[Scala EE Remote](#new-scala-ee-remote-pages-that-live-on-the-server) 0.10.1**, a preview: pages that live on the server and
  are only shown by the browser.

Written, on the `master` branch of its library and not released yet:

- **Live data.** A query that runs again when a commit changed what it read, a model on the server that the one in the
  browser follows, and streams of events in a REST contract.
- **PostgreSQL 15 to 19**, where 1.1 needs 19.

[What 1.2 brings](https://github.com/anjunar/scala-ee-docs/blob/master/content/en/start/next.md) has the list, with a page for each, what to look at before a move,
and how to try what is not released.

## Built with it

- [The tutorial's blog](https://github.com/anjunar/scala-ee-blog-projekt): PostgreSQL, sign-in, a Markdown editor and
  pages rendered on the server. One code base for the JVM, a native image and Node.js.
- [JCommander](https://github.com/anjunar/jcommander): a two-panel file manager for Windows, Linux and macOS, with CDI
  and the UI library on JavaFX, shipped as a native image.
- [JMail](https://github.com/anjunar/jmail): an email client for Windows that keeps its messages in SQLite through the
  ORM. In early development.
- [Ember](https://github.com/anjunar/scala-ee-ui-ember): a rich-text editor for the browser and JavaFX, with a
  [live demo](https://anjunar.github.io/scala-ee-ui-ember/).
- [docs.anjunar.com](https://docs.anjunar.com/en): the documentation itself.

## Questions and contributions

Ask anything about the family in the [discussions](https://github.com/anjunar/scala-ee/discussions). A bug belongs in
the repository of the library where it shows; if you are not sure which one that is, open it here. Please report a
vulnerability privately, as the `SECURITY.md` of each library describes.

## Licence

[MIT](LICENSE), like every library of the family.
