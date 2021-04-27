# HOWTO: Dev: Testing & Coding best-practices.

This is mainly about testing, but it contains also a small chapter about _generic coding best-practices_, and it should always be relevant in any chosen language, be it Ruby, Python, Javascript or whatever.


## 0.1. Index (jump list):

1. [References](HOWTO-dev-testing-best_practices#1-references)

2. [Test writing](HOWTO-dev-testing-best_practices#2-test-writing)
  - [2.0. General approach](HOWTO-dev-testing-best_practices#20-general-approach)
  - [2.1. In-depth approach (improvements suggestions for any legacy code)](HOWTO-dev-testing-best_practices#21-in-depth-approach-improvements-suggestions-for-any-legacy-code)
    - [2.1.1. How to cover a use case: define your Domain (Or: the Science behind Given What context)](HOWTO-dev-testing-best_practices#211-how-to-cover-a-use-case-define-your-domain-or-the-science-behind-given-what-context)
    - [2.1.2. Decomposition of features / Bottom-up approach](HOWTO-dev-testing-best_practices#212-decomposition-of-features--bottom-up-approach)
    - [2.1.3. Do Not test Library code](HOWTO-dev-testing-best_practices#213-do-not-test-library-code)
    - [2.1.4. Refactoring: avoid repetitions, code duplication and more](HOWTO-dev-testing-best_practices#214-refactoring-avoid-repetitions-code-duplication-and-more)
    - [2.1.5. Unit testing focus: test the messages objects exchange, not the object itself](HOWTO-dev-testing-best_practices#215-unit-testing-focus-test-the-messages-objects-exchange-not-the-object-itself)
    - [2.1.6. "No broken windows!"](HOWTO-dev-testing-best_practices#216-no-broken-windows)

3. [Abstract Principles for better coding (in general)](HOWTO-dev-testing-best_practices#3-abstract-principles-for-better-coding-in-general)
   - [3.1. "Don't Repeat Yourself" - DRY](HOWTO-dev-testing-best_practices#31-dont-repeat-yourself---dry)
   - [3.2. Single Responsibility Principle - SRP](HOWTO-dev-testing-best_practices#32-single-responsibility-principle---srp)
   - [3.3. "Tell, Don't Ask"](HOWTO-dev-testing-best_practices#33-tell-dont-ask)
   - [3.4. Law of Demeter](HOWTO-dev-testing-best_practices#34-law-of-demeter)
     - [3.4.1. Multiple dots & multiple assignments](HOWTO-dev-testing-best_practices#341-multiple-dots--multiple-assignments)
   - [3.5. Composition Over Inheritance](HOWTO-dev-testing-best_practices#35-composition-over-inheritance)
     - [3.5.1. Dynamic vs. Static](HOWTO-dev-testing-best_practices#351-dynamic-vs-static)
   - [3.6. Open/Closed Principle](HOWTO-dev-testing-best_practices#36-openclosed-principle)
   - [3.7. Dependency Inversion Principle - DIP](HOWTO-dev-testing-best_practices#37-dependency-inversion-principle---dip)


---


## 1. References

- [How We Test Rails Applications](https://thoughtbot.com/blog/how-we-test-rails-applications) :link:, by Thoughtbot, the company behind FactoryBot, Paperclip or the capybara-webkit driver (for example)
- [Better Specs](https://www.betterspecs.org/) :link:, a trove of shared ideas & best practices mainly focused on testing in Rails


### 1.1. A bit dated, but still valid resources:

- [Sensible tests for happiness](http://fredwu.me/post/59395419899/writing-sensible-tests-for-happiness) :link:
- [Testing w/ RSpec and FactoryGirl: Model specs](http://everydayrails.com/2012/03/19/testing-series-rspec-models-factory-girl.html) :link:
- [Testing w/ RSpec and FactoryGirl: Controller specs](http://everydayrails.com/2012/04/07/testing-series-rspec-controllers.html) :link:
- [Testing w/ RSpec and FactoryGirl: Requests specs](http://everydayrails.com/2012/04/24/testing-series-rspec-requests.html) :link:

### 1.2. Diggin' deeper:

- [Official Rails testing guide](https://guides.rubyonrails.org/v5.0/testing.html) :link:, for Rails 5.0
- [Cucumber open docs](https://docs.cucumber.io/docs/cucumber/) :link:
- [RSpec docs landpage](https://rspec.info/documentation/) :link:
- [Technical Debt](https://martinfowler.com/bliki/TechnicalDebt.html) & [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) :link:


---


## 2. Test writing

### 2.0. General approach

- Use **RSpec** tests to have a reliable source of _bottom-up_ functionalities, tested in isolation and with a fine-grained resolution. Imagine each single RSpec test file as a description of your individual "Lego blocks" or puzzle pieces of your whole application.

- You can also create integration tests in RSpec, for testing the interaction between each individual "block" that will build up a single feature. When creating integration tests in RSpec, it's better to focus on individual features in specific contexts, having different `spec` files handle different cases if the feature or context is particularly complex.

- Use **Cucumber** for any specific integration testing (_top-down_) that requires browser interaction, such as user acceptance testing, complex authentication or any other required user-flow that has to be validated as a feature spec.

- Application or API routes or simple authentication flows can be tested as well using bare-bone RSpec controller testing or wrapping a single functionality inside a strategy class and spec'ing it by including the controller helpers.

- Regarding overall obtained code-coverage and build stability, prefer writing **RSpec** examples over _Cucumber_ whenever possible, even if just for performance reasons. Cucumber feature specs involve an external running headless browser and are extremely more slow when compared on the same individual feature tested with a handful of RSpec examples covering the controller action(s), models and strategies involved in it.

- Regarding any specific or required user flow, prefer writing **Cucumber** features over _RSpec_, because having a fixture user click on an actual rendered page is the best way to be certain that the feature will behave as expected.

- Each test should focus on just one thing, testing just one output, following the "single responsibility" principle (as the implementation should).

- Tests shouldn't replicate implementation details and provide a false sense of security, but should be as randomized as possible.

- Tests should run reasonably quickly and not slow down your application development, but should you guide towards a better architecture.

- If your current build is not solid green, you'd want to focus on fixing the flaky results first. Then you can aim at increase the test coverage or refactor existing code in order to improve maintainability and reuse.

- Learn to love your tests, #1: a good, stable green coverage, beside providing you with a sense of security you may not have experienced before, is the ground start you need to improve any system as well as your know-how.

- Learn to love your tests, #2: they will give you a tremendous opportunity to learn part of the system you don't know or understand that well. Use the time you spend on writing or fixing them to repay as much ["Technical Debt"](https://martinfowler.com/bliki/TechnicalDebt.html) as you can.

- Learn to love your tests, #3: if you're not loving your tests, you're probably doing it wrong. _(I could probably go on like this for an hour, but I think you get the point...)_

- Unfortunately, most of the times a compromise is inevitable - and you shall find several examples of it throughout the source code. If you spot candidates for future refactoring, take note and come back later when the timing is more favorable.


### 2.1. In-depth approach (improvements suggestions for any legacy code)

Look for key areas of the system that need the test coverage, and strive to cover them all.

Typically, use:

- unit & functional tests for model behaviors & testing service objects or strategy classes;
- integration tests for controller actions;
- request tests for API endpoints or defined routes;
- isolated Javascript tests;
- view testing only for critical business-logic features that are expected to be rendered (and not subject to much change from release to release);
- high-level integration/acceptance tests in Gherkin (Cucumber).


#### 2.1.1. How to cover a use case: define your Domain (Or: the Science behind `Given` _What_ context)

In Mathematical Function Analysis, you have to define the _Domain_ in which the function you're analyzing is defined, or if it yields any invalid results.

As a resulting graph of the function, you may obtain a continuous line in most of the parts of the function (in which is "well defined"), plus several "holes" or discontinuity "spikes" (singularity points) in which the function is _not_ defined at all (yields errors or exceptions).

Well, for 100% coverage, you need to cover with tests both the continuity _and_ the discontinuity points. So, you'll want to test your method or function for both valid _and_ invalid parameters.

Covering the _continuity_ with tests is as easy as expecting a valid result from valid parameters from your function.

But how many _discontinuity points_ does you function or method have in its domain? (Answer: you need to have a clear picture of the Domain in which your method is defined)

Will it go nuts for a single `nil` value? How it will behave when called with a `String` instead of a `Number`? How stable the result's gonna be, given those singularity points?

Remember, though, that focusing on obtaining a generic full coverage of _every_ method and object _is even harmful in the long run_ (besides the obvious technical reasons) - if not only for your personal stress and probably cause of future burn-out.

What you should really do instead, is focusing on decomposing the "key areas" that highlight your Business Logic features, and strive to cover them all, so that high-level testing of any feature that involves the individual objects is partially already covered by the bottom-tier tests.
See next section for this.


#### 2.1.2. Decomposition of features / Bottom-up approach

If you're able to separate all those "key areas" into individual strategic "Business Logic" classes, you'll have single objects to test in isolation.

Imagine, for example, that you want to reach a pretty solid testing of a building replica made with plastic blocks (like Lego bricks).

The approach that earns you most confidence and makes the whole "building replica" regression-error-free is a _bottom-up_ approach: start with testing the individual custom bricks (custom classes, generic strategy objects, models & helpers) that shape your building, then work logically your way up, tier by tier, by testing the kind of interaction or binding between these (controller actions or routes), ending with functional or integration tests of all things combined (Gherkin/Cucumber).

Use the Strategy Pattern to decompose complex actions into single-responsibility objects, that can be recycled over and over again, so to reduce redundancy and obtain a single authoritative source for solving a specific task.

While BDD (Behavior-Driven Development) works its way mainly _top-down_ (use case description => step implementation), using an inverse approach, like this _bottom-up_ decomposition, is best suited when refactoring and improving an existing code base and allows TDD to be carried out anyway.

(If the existing macro-feature which you're decomposing was already covered with a higher-level or integration tests, you can _Test-Driven Develop_ the new strategy objects and refactor that feature consequently, after you've covered the bottom tier).


#### 2.1.3. Do Not test Library code

Writing application-specific business logic is difficult enough, you really should not test functionalities provided by the framework or libraries.

Any included gem (starting with ActiveRecord or anything else in the application stack) or other custom library that allegedly has tests elsewhere. _Those should be taken somewhat as "granted"._ Focus on the code you wrote or the objects you've added to the framework.

If you're adding a custom-made strategy object to a `lib` folder though, provide relative tests and make the object covered as much as possible: `lib` stuff is supposed to be cornerstone for several services, so it should be reliable as well.


#### 2.1.4. Refactoring: avoid repetitions, code duplication and more

Identify repetitions and refactor them into helpers or partials if it's in a view, or in different service or strategy objects if it's generic code or business-logic related.

A generic _validation method_ can be extracted into a _Validator Object_, a recurring API call into a _Service Object_, a shared set of useful constraints or values into a _Value Object_, a Business Logic-related action into a _Strategy Object_. (The list grows quite a bit.)

For instance, spotting the same code repeated or copy-pasted in different _View_ code locations is enough for having that substituted with a single `render(partial: ...)` call in each.

The same goes for inline values: avoid putting inline values scattered throughout your code, and use constants instead.

Go as far as avoid using _any string literals_ in your code, even for text error messages that do not need translation.
By using the `I18n` library instead, you'll have a _single authoritative place_ where all your text are defined (`your_app_context.en.yml`).

This will allow also to test any error messages by their `I18n` key in any context (running environment and test), with something like:

```ruby
expect( error_message ).to eq(
  I18n.t('path_to_error.message_string_in.yaml_file.key_value')
)
```

You can keep you bias for spotting code repetitions as high as you want, but with little experience, you'll see that most of the times:

- 2-3x is enough for partial extraction in views;
- 3-4x is enough for code extraction in a single-responsibility object;
- 2-3x times is enough for inline values & generic text strings;
- if a single method cannot be understood at a glance (it needs screen scroll or it is too long, or too complex: about more than 30 seconds read), than it is probably well suited for refactoring.


**Look out for code branches with conditionals that multiply the execution paths.**
The more execution paths you'll have, the harder will be to keep track of everything and follow the correct run path at a glance.

Any conditional branch (be it a `if ... elsif ... else`, a `case` or any other conditional jump) can be delegated further up the object chain by using a proper Object Type in OOP, like when your method has to behave differently depending on a `User` type (or action or related activity).

Delegating the custom Type generation to a Factory, for one, is the best way to move the conditional branch further up the chain (or down, depending on point of view), so you'll have a _single place_ where the type selection is made. And consequently you'll have a single place to start from which keep track of the execution path.

Much, much more can be said about reducing execution paths and complexity by using object composition, polymorphism and proper OO features.

Suggested watch, with easy code examples: ["Polly wants a message", a 2018 Sandy Metz talk](https://www.deconstructconf.com/2018/sandi-metz-polly-want-a-message) :tv::link:


#### 2.1.5. Unit testing focus: test the messages objects exchange, not the object itself

Unit testing should be fast, stable (reliable) but also with as few lines as possible without compromising coverage. This is were the core bottom tier part of your application should be tested.

Unit testing is the perfect place for mocks, which allow you to just focus on the message being exchanged between objects, instead of the values being handled.

Generically speaking, tests should never replicate or be bound to objects implementation in any way but rather be based on their _interface_, - that is - the messages (or methods) sent & exchanged between them.

If you imagine your application as a tangle of messages exchanged between isolated objects, you'll see that there are basically two types of messages:

- **"Query"**: return data / change nothing => _doesn't have side effects_

- **"Command"**: return nothing / change data => _has side effects_

Depending on message origin and destination (incoming, to/from self & outgoing), you will need to test them in a different way:

- test _incoming **query** messages_ by making assertions about what they send back (assert result)
  - => test the interface (not the implementation)


- test _incoming **command** messages_ by making assertions about direct public side effects
  - => only the _receiver_ of incoming messages has _sole responsibility_ for asserting result of direct side effects (test those there and nowhere else)


- do not test messages sent to `self`
  - => _ignore all private methods_, always


- do not test _outgoing **query** messages_, because the _receiver_ object must already test them
  - => don't make assertions about their result message values; don't expect to send them
  - => if a message has no visible side effects, it's _invisible_ to the rest of the application and the sender should _not_ test it


- test _outgoing **command** messages_ just by expecting the outgoing messages to be sent, but not the actual side effects of the messages
  - => don't make assertions about their "final" side-effects:
    - testing side-effects creates a binding between the object and a possibly far-reaching side effect
    - the outgoing command message needed to perform the action is an incoming command message for another _receiver_ object, which is the sole responsible of testing it
    - make assertions about side-effects only during Integration Testing (not in Unit Testing)
    - break this rule only if side effects are stable, cheap and close (the further away these occur down the object line, the costly it is the binding it creates with the subject)


Suggested watch, with code examples: [Rails Conf 2013, "The Magic Tricks of Testing" by Sandi Metz](https://youtu.be/URSWYvyc42M?t=334) :tv::link: (quite dated, but always valid)


#### 2.1.6. "No broken windows!"

The ["Broken windows theory"](https://en.wikipedia.org/wiki/Broken_windows_theory) :link: comes from Criminology and basically states that any signs of vandalism or anti-social behavior left uncorrected in a street will encourage more anti-social behavior in it, escalating to a point of "attraction for crime".

When testing, this specifically refers to any "flaky" test or random failure left uncorrected. Over time, developers tend to "loose faith" in the reliability of the test suite and will progressively ignore failed builds over other priorities.

Your test suite should be :green_heart:, whatever it takes.

_"But how do I correct a flaky test?"_, I hear you say... There could be several reasons behind random failures, but most of the times is in how the test was designed, and 90% of the times it has to do with test domain definition.

The test data domain is the fixture set you're building to prove your case: if this relies on other parts of the system, running a randomized test sequence will generate random cases in which the data you're testing won't be inside the expected values range.

Fixtures used for the tests should be as random as possible, matching as much as possible the actual range of expected values for the outcome. Eradicate any ties with possible data outcomes from previously run checks: these are typically the source of your expectation failures.

For example, if you define a shared `User` instance with a `let`, shared between contexts and that instance is somehow changed in an expected field value inside one of the previous checks, this will yield to random failures between test runs.

If you're unsure, use a _local_ `let` definition for each context. Share data in between contexts only when you're actually sure this won't get changed if the execution order changes.
Don't rely on the sequence in which you write the tests, but imagine each `context` or `describe` as a semi-isolated case, in which anything defined and persisted in a parent context may leak in your domain set.

Running multiple times the same test will also help you spot random failures. This can be done easily in a couple of ways:

  - When `guard` is running on an open console (in background), just use a `c path_to/project/file_spec.rb` to force a file update so that Guard will re-run the "changed" file.

  - Launch multiple times the same test by specifying the line number directly, or use a Bash loop to see if you can catch any random failure, like this:
  ```bash
    $> for i in {1..20}; do bin/cucumber --format pretty features/swimmer/radio.feature:18 ; done
  ```

The wrappers inside `bin/` (for `rspec` & `cucumber`) use Spring as application pre-launcher. So, if you have a `spring server` running in another console, the multiple execution of the same test will take definitely less than normal.


---


## 3. Abstract Principles for better coding (in general)

### 3.1. "Don't Repeat Yourself" - DRY

> Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.

It’s important to understand that this principle states that _knowledge_ should not be repeated; it does not state that _text_ should never be repeated.

For example, you may repeat calling a `save` method over and over again for a group of different instances throughout the implementation of a class without breaking this rule.

But if the _same sequence of calls_ is repeated elsewhere because it's a required procedure to update a group of entities, this same block of code is the perfect candidate for being refactored in a single method call - which would then become the single source of this knowledge/procedure.

Following this principle is one of the best ways to prevent bugs and move faster. Every duplicated piece of knowledge is a bug waiting to happen.

Many development techniques are really just ways to prevent and eliminate duplication, and many "code smells" are just ways to detect existing duplication.


### 3.2. Single Responsibility Principle - SRP

> A class should have only one reason to change.

...Or...

> Objects should be a simple: do just one thing (and do that good).

Classes with fewer responsibilities are more likely to be reusable, easier to understand and faster to test. They are easy to change and require fewer changes after being written.

Although this appears to be a very simple principle, deciding whether or not any two pieces of behavior introduce two reasons to change is difficult, and obeying SRP rigidly can be frustrating.

One of the primary goals of SRP is to promote cohesive classes. The more closely related the methods and properties are to each other, the more cohesive a class is.

Every application develops a few black holes that like to suck up as much responsibility as possible, slowly turning into "God" classes. The `User` class falls typically in this case.

Instead, try to use a focused _Strategy class_ to extract behavior and encapsulate a single action or feature in a dedicated object.

For example, if you have a `User#accepted_policies` method that filters out and collects all accepted policies by a `User`, this could become a good candidate for a new focused object like a `User::AcceptedPolicies::Retriever` or something like that.

Isolated objects are easier and faster to test & check, especially with a test framework like RSpec or Minitest.


### 3.3. "Tell, Don't Ask"

Whenever possible, **DO NOT** rely on querying external objects and absolutely **DO NOT** _make decisions for them_ (unless they fall into the Strategy Pattern - which is the point why they were designed for).

Instead, **_tell other interacting objects what it's needed to be done by using specific Types that encapsulate already that functionality._**

For example, an `Order` class managing a user credit for something like a `order.charge(user)` _should not_ check a `User` class for something like `user.has_valid_credit_card?` but should instead pass itself & the user to an external strategy object, like a `CreditCardValidator`, that allows or blocks the incoming order with a simple call like:

```ruby
CreditCardValidator.new.charge(order, user)
```

In the example, the `Order` class can still perform the order which is supposed to do, and it delegates any check for the credit card information to the `CreditCardValidator` by telling it just what it needs to be done.

The logic condition has been moved from the `User` class to a proper strategy class, while the state of the `Order` remains stored in the object itself.


- _Encapsulate logic conditions_ under which an operation can be performed in one place.

- _Encapsulate the state_ within the object the uses it, exposing only operations that can be performed based on that state (hiding the state behind private methods and local instance variables).

- _Use a Minimal Public Interface:_ in many cases, following "tell, don’t ask" will result in the smallest possible public interface between classes.

- _Public methods are a liability:_ before they can be changed, moved, renamed or removed, you will need to find every consumer class and update each one accordingly.


### 3.4. Law of Demeter

> A method of an object should invoke only the methods of the following kinds of objects:

  1. itself
  2. its parameters
  3. any objects it creates/instantiates
  4. its direct component objects

Like many principles, the Law of Demeter is an attempt to help developers manage dependencies.

The law restricts how deeply a method can reach into another object's dependency graph, preventing any one method from becoming tightly coupled to another object’s structure and avoid over-entangling a method with another object’s dependencies.


#### 3.4.1. Multiple dots & multiple assignments

Any method call nested deeper than the immediate sibling violates this law: any 2+ dot chain (starting from a 3-level depth) can be see as a _code smell_ according to the law.

So, something like `user.discount( account.plan.price )` should rather _delegate_ any subsequent query either to `Account` or `Plan`, using for example a Rails `delegate` or a Delegator class.

If you find yourself writing lots of delegators, consider changing the consumer class to take a different object. For example, if you need to delegate numerous `User` methods to `Account`, it’s possible that the code referencing `User` should actually reference an instance of `Account` instead.

Also, the "multiple dots" issue could be hiding behind multiple assignment statements (but the code smell remains). Like this:

```ruby
# in User class:
# (BAD: don't do this)
def discounted_plan_price
  account = user.account
  plan = account.plan
  discount( plan.price )
end

```

This is **not** a solution, but rather some kind "sweeping the dust under the rug". It still violates the Law of Demeter, because `plan` isn’t an explicit parameter, an instantiated object or a direct subcomponent.

Better:

```ruby
# in User class:
has_one :account
delegate :discounted_plan_price, to: :account
```

```ruby
# in Account class:
has_one :plan
delegate :price, to: :plan

def discounted_plan_price
  discount( price )
end
```


### 3.5. Composition Over Inheritance

In class-based object-oriented systems, composition and inheritance are the
two primary methods of reusing and assembling components.

Composition Over Inheritance suggests that, when there isn't a strong case for using inheritance, developers implement reuse and assembly using composition instead.


#### 3.5.1. Dynamic vs. Static

In the _Inheritance model_, the components are assembled statically.

For example:

```ruby
class InviterController < AbstractController::Base
  # ...shared includes, view_paths & email settings...

  private

  def render_message_body
    render template: 'invitations/message'
  end
end

class EmailInviterController < InviterController
  def initialize(invitation)
    @invitation = invitation
  end

  def deliver
    Mailer.invitation_notification(@invitation, render_message_body).deliver
  end
end

class MessageInviterController < InviterController
  def initialize(invitation, recipient)
    @invitation = invitation
    @recipient = recipient
  end

  def deliver
    Message.create!(
      recipient: @recipient,
      sender: @invitation.sender,
      body: render_message_body
    )
  end
end
```

In the _Composition model_, on the other hand, the components are assembled dynamically.

Keeping up with the same example:

```ruby
class InvitationMessageController < AbstractController::Base
  # ...shared includes, view_paths & email settings...

  def initialize(invitation)
    @invitation = invitation
  end

  def body # (this time the body is public)
    render template: 'invitations/message'
  end
end

class EmailInviter
  def initialize(invitation)
    @invitation = invitation
    @body = InvitationMessageController.new(@invitation).body
  end

  def deliver
    Mailer.invitation_notification(@invitation, @body).deliver
  end
end

class MessageInviter
  def initialize(invitation, recipient)
    @invitation = invitation
    @recipient = recipient
    @body = InvitationMessageController.new(@invitation).body
  end

  def deliver
    Message.create!( recipient: @recipient, sender: @invitation.sender, body: @body )
  end
end
```

In this implementation, note how there's a clear boundary between the common behavior in `InvitationMessageController` and the variant behavior in `EmailInviter` and `MessageInviter`.

The Inviter classes access reusable behavior by invoking public methods like `body` on the shared class.

The two implementations are fairly similar but differ in how each component is assembled.


Ruby is not a compiled language and everything is evaluated at run-time, so
claiming that anything is assembled statically may sound like nonsense.
However, there are several ways in which inheritance hierarchies are essentially written in stone, or static:

- You can't swap out a superclass once it’s assigned.
- You can't easily add and remove behaviors after an object is instantiated.
- You can't inject a superclass as a dependency.
- You can't easily access an abstract class’s methods directly.

On the other hand, everything in a composition model is dynamic:

- You can easily change out a composed instance after instantiation.
- You can add and remove behaviors at any time using decorators, strategies, observers and other patterns.
- You can easily inject composed dependencies.
- Composed objects aren't abstract, so you can use their methods anywhere.

Using subclasses _(Inheritance)_ introduces a subtle problem into your domain model: it assumes that your models follow a hierarchy; that is, it assumes that your types fall into a tree-like structure. The more complex the tree, the more rigid the structure becomes and less open to change.

_Composition,_ on the other hand, provides several ways out of this mess, such as using a decorator to add admin functionality to the Inviter.

Once you build objects with a reasonable interface, you can combine them endlessly with minimal modification to the existing class structure.


Although composed objects are largely easy to write and assemble, there are
situations in which they hurt more than inheritance trees:

- **_Inheritance cleanly represents hierarchies._** If you really do have a hierarchy of object types, **use Inheritance**.

- **_Subclasses always know what their superclass is, so they’re easy to instantiate._** If you use composition, you’ll need to instantiate at least two objects to get a usable instance: the composing object and the composed object.

- **_Using composition is more abstract,_** which means that you need a name for the composed object. In our earlier example, all three classes were "inviters" in the inheritance model, but the composition model introduced the "invitation message" concept. Excessive composition can lead to vocabulary overload.


### 3.6. Open/Closed Principle

> Software entities (classes, modules, functions, etc.) should be
open for extension, but closed for modification.

The purpose of this principle is to make it possible to change or extend the behavior of an existing class without actually modifying the source code to that class.

- Every time you modify a class, you risk breaking it, along with all classes that depend on that class. Reducing churn in a class reduces bugs in that class.
- Changing the behavior or interface to a class means that you need to update any classes that depend on the old behavior or interface. Allowing per-use extensions to a class eliminates this domino effect.

**_Inheritance_** is one of the most common ways to extend an existing class without modifying it: just create a new subclass.

For example, picture the need to send custom email invites through an `Invitation` class, some of which are unsubscribeable by the user.
Instead of adding a conditional branch in the delivery method of the invitation message, you could write an `UnsubscribeableInvitation < Invitation` to handle the custom unsubscribe behaviour of its ancestor.


Using a **_Decorator_** is another way to extend a class without modifying it.

A Decorator basically acts like a subclass of the original object, making the same methods of the original class available in itself, thus giving you the ability to add more functionalities to the original without modifying it.

Decorators are perfect for class extension in certain context-specific tasks, like when adding representational methods to a data object.
As an example, you could have a bare-bone `MailMessage` class for the actual text contents of a message, plus its `MailMessageDecorator` counterpart, focused just on formatting the output data from the original class.

You could use a dedicated `gem` like [Draper](https://github.com/drapergem/draper) :link:, or simply use Ruby's [`DelegateClass` method](https://apidock.com/ruby/Object/DelegateClass/instance) which is used to setup delegation in classes.
Be aware, though, that Ruby’s `DelegateClass` doesn’t combine well with `ActionPack`’s polymorphic URLs.


Another option is to use **_Dependency Injection_** by sending the correct Type of the action to the method that has to deliver it.

The only prerequisite is the forethought required when designing the class you want to extend, in order to implement the _Inversion of Control_ that allows you to specify the Type of the subject.

Considering the previous example, if we have an `invitation.deliver` method that actually has to send out the emails or the message invites, you could specify to it which type of action has to be carried out by passing a custom Mailer type to it. Like this:

```ruby
invitation.deliver( UnsubscribeableMailer )
```

The custom type `UnsubscribeableMailer` is injected as a parametric dependancy in `deliver`, which thus inverts the control of the implementation to the outside of the class you want to be extendable.
Instead of having the Mailer decide which kind of invitation message we have to send depending on its type (_active role_), it's mailer's type that automatically "decides" the only possible type of invitation that has to be sent (_passive role_ for invitation => _active role_ for mailer => _inversion of control_).


As a further view on the subject of class extendability, given almost everything is _open and dynamic_ in Ruby, you could also try to extend and modify an existing class by _"monkey patching"_ it dynamically.

In our experience, though, this should be your last resort in design and may yield to inconsistencies with existing library objects. (Imagine overriding a method that is expected to behave in its original version from some of the existing objects: _not_ a good approach.)


### 3.7. Dependency Inversion Principle - DIP

> A. High-level modules should not depend on low-level modules. Both should depend on abstractions.
>
> B. Abstractions should not depend upon details. Details should depend upon abstractions.
>
> _(Bob Martin)_

This is a very technical way of proposing that developers _invert control_, as previously seen.

```
  [ High-level modules ] ----\
                             |
  [ Low-level modules ] -----+---> [ Abstractions ]
                             |
  [ Generic details ] -------/
```

Philosophically speaking, this may seem counter-intuitive, at first. One could say that it's usually the other way around: it's the "small details" that control and define what "actual shape" will take an applied abstraction. But this is indeed about extracting away this control from the details, into the form of another proper abstraction.

_Inversion of control_ is basically a technique for keeping software flexible, delegating decision and control to the place where the decision is "best taken", or it's closer its data source. (**¹**)

It combines best with **_small classes_**, with **_single responsibilities_**.

_Inverting control_ means assigning **_dependencies at run-time_**, rather than statically referencing dependencies at each level.

This can be hard to grasp as a stand-alone abstract concept, but it's easy to achieve as the _result_ of many of the principles and approaches described so far.

You can use the following solutions to refactor towards _DIP-compliance:_

- _Inject dependencies_ to **_Invert Control_**.

- Refactor by **extracting _classes_**, to make smaller, focused objects that are easier to **_compose_** and **_inject_**.

- Refactor by **extracting _Decorators_** to make it possible to package a decision that involves multiple classes and **_inject_** it as a single dependency.

- Replace _callbacks_ with methods to make **_Dependency Injection_** easier.

- Replace _conditionals_ with **_polymorphism_** to make **_Dependency Injection_** easier.

- Replace _Mixin_ with _Composition_ and replace subclasses with **_Strategies_** to make it possible to decide dependencies **_abstractly at run-time_**.

- Use a **_Custom Type or Class as Factory_** to make it possible to abstractly instantiate dependencies without knowing which class is being used and without writing abstract Factory classes (**¹**). Because classes are objects in Ruby, every class can act as an abstract factory; using a class as a factory allows us to remove most explicit factory objects.


(**¹**) - _Keep in mind the `invitation.deliver( UnsubscribeableMailer )` example from the previous chapter._


---
