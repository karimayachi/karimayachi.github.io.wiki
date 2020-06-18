The recent years have seen a paradigm shift in web development and the rise of Composition frameworks. Whereas the previous decade was dominated by a focus on Separation of Concerns (SoC), and architectural patterns such as MVVM that facilitated developing with SoC.
We believe that one isn't better than the other, nor should one replace the other. There is a time and a place for both, depending on the application and the architecture.
Composition really shines when it comes to reusable and/or distributable building blocks and small applications, where SoC is great for Enterprise sized applications with large code-bases that are constantly under construction. And even if your main architecture requires a SoC approach there is still a place for components, for instance in the form of an UI library.

Unfortunately most, if not all modern (composition-)frameworks force a big part of their architecture on the developer. We love all the modern frameworks, as they are powerful methods of creating rich applications. However, we strongly feel that opinionated frameworks are no substitute for deliberate architecture.

On the other hand, the existing MVVM-libraries are getting rapidly outdated and don't interact well with modern components or development styles.

We created _insert name here_ from our standpoint that **you** know best what kind of architecture would fit your application and the context of your application landscape. If you want to use MVVM style coding: be our guest. If you want to use Composition: that's great. Use both? No problem.

And for the less experienced developer there are templates available to get you started quickly, either with a composition-style application or with a MVVM-style application.

### Seperation of Concerns
#### SoC in MVVM (horizontal SoC)
#### SoC in Composition (vertical SoC)

### Vertical seperation
If you look at the vertical seperation of a typical application, there are roughly three different abstraction levels:
- Low: generic building block elements
- Intermediate: application specific elements
- High: Business Logic and User Flow elements

#### Low abstraction level
At this level, the application consists of reusable, generic building blocks. These elements have a function that is generic to most applications. Think of an UI-library with text-field inputs, checkboxes, pills, icon-buttons, etc. But also a bit more abstract: maybe a user card with an avatar. These elements are not specific to the application and are probably configurable (by CSS, attributes, etc) to fit your application. They usually implement a well understood interface to communicate with your application (value-properties, onChange-events, etc) and are reused many times both within and outside of your application.

#### High abstraction level

#### Intermediate abstraction level

### Library vs Framework
Frameworks usually 'force' the developer to code in a certain way, using certain techniques, certain methods and concepts. And that is not a bad thing! In contrary: this can provide a great developer experience. For instance, it can be a great way for beginning developers to avoid common pitfalls and bad practices. For the experienced developer it offers (in general) that a lot of work on non-functional things like performance, security and UI-visuals is already covered, so the developer can focus on writing the business logic.

If using a Framework has so many advantages, than why would we think unopinionated libraries are better? Well, we don't. We love Frameworks for all the aforementioned reasons. 

However...

_(and this is a big 'however')_

...no concept, no Framework and no methodology is perfect. Each method has it's own imperfections or use cases for which it's less suited. Building large applications usually means that you'll encounter many of these situations many times. And while using a Framework helps you out 90% of the time, it's this 10% where you feel limited in your options and you may have to settle for a less than optimal solution, if the optimal solution is not part of the Frameworks standards.

This is what we mean by deliberate architecture. A standard architecture is enormously better than no architecture, but even better still is an architecture that was created by you with your application in mind.

That is why we don't impose a method on the developer. Rather we offer a set of tools that allow you to choose the right method for every (abstraction) level of your applications stack, while maintaining a consistent syntax and workflow.

### Build for speed
We have build _insert name here_ with rendering speed in mind. Most Composition frameworks nearly require an SSR module or plugin to approach a native performance experience. With _insert name here_ we stripped most of the ancient browser compatibility code that makes most frameworks bloated and underperformant, while still maintaining compatibility with a wide range of browsers. We believe the choice for SSR is a valid one, but shouldn't be made just to compensate for lack of performance of a framework.

### MVVM Reinvented
The 15 years after the introduction of MVVM have seen many flaws and pitfalls, but also fixes and best practices. _insert name here_ sets out to embrace those practices to create a great MVVM and SoC experience.

Some of the points that are addressed:
- _(placeholder)_ Decoupling the ViewModel from the library
- _(placeholder)_ Decoupling the View from the ViewModel
