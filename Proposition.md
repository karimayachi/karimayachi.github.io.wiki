The recent years have seen a paradigm shift in web development and the rise of Composition frameworks. Whereas the previous decade was dominated by a focus on Separation of Concerns (SoC), and architectural patterns such as MVVM that facilitated developing with SoC.
We believe that one isn't better than the other, nor should one replace the other. There is a time and a place for both, depending on the application and the architecture.
Composition really shines when it comes to reusable and/or distributable building blocks and small applications, where SoC is great for Enterprise sized applications with large code-bases that are constantly under construction. And even if your main architecture requires a SoC approach there is still a place for components, for instance in the form of an UI library.

Unfortunately most, if not all modern (composition-)frameworks force a big part of their architecture on the developer. We love all the modern frameworks, as they are powerful methods of creating rich applications. However, we strongly feel that opinionated frameworks are no substitute for deliberate architecture.

On the other hand, the existing MVVM-libraries are getting rapidly outdated and don't interact well with modern components or development styles.

We created _insert name here_ from our standpoint that **you** know best what kind of architecture would fit your application and the context of your application landscape. If you want to use MVVM style coding: be our guest. If you want to use Composition: that's great. Use both? No problem.

And for the less experienced developer there are templates available to get you started quickly, either with a composition-style application or with a MVVM-style application.

### MVVM Reinvented
The 15 years after the introduction of MVVM have seen many flaws and pitfalls, but also fixes and best practices. _insert name here_ sets out to embrace those practices to create a great MVVM and SoC experience.

Some of the points that are addressed:
- _(placeholder)_ Decoupling the ViewModel from the library
- _(placeholder)_ Decoupling the View from the ViewModel

### Build for speed
We have build _insert name here_ with rendering speed in mind. Most Composition frameworks nearly require an SSR module or plugin to approach a native performance experience. With _insert name here_ we stripped most of the ancient browser compatibility code that makes most frameworks bloated and underperformant, while still maintaining compatibility with a wide range of browsers. We believe the choice for SSR is a valid one, but shouldn't be made just to compensate for lack of performance of a framework.

### Seperation of Concerns

### Library vs Framework