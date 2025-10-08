# Angular project AGENTS instructions and best practices

## Techs tack

* Dependencies:
  * Angular 20.2.4 (all @angular/* with appropriate versions)
  * primeng 20.1.1
  * zod 3.24.3
  * tailwinds 4.1.12
  * @ngx-translate/core 17.0.0
  * @ngrx/signals 20.0.1

* Dev dependencies:
  * jest 30.1.3
  * jest-environment-jsdom 30.1.2
  * jest-preset-angular 15.0.0
  * ts-node 10.9.2
  * Typescript 5.8.3


## Dev env tips
* If the file package.json exists, then read tech tack from it. If you're in the Linux context, to read this, you can use command `jq -r '("* Dependencies:", (.dependencies | to_entries | .[] | select(.key | startswith("@angular/") | not) | "  * \(.key) \(.value | gsub("^[\\^~]"; ""))"), (if .dependencies["@angular/core"] then "  * Angular \(.dependencies["@angular/core"] | gsub("^[\\^~]"; "")) (all @angular/* with appropriate versions)" else empty end), "", "* Dev dependencies:", (.devDependencies | to_entries | .[] | "  * \(.key) \(.value | gsub("^[\\^~]"; ""))"))' package.json`.

## Development practises
* Don't use comments.
* Don't use any console.log() or debugger.
* Don't use any third-party library other than listed in the tech tack. But if you see it super valuable, you can suggest it by showing insights about potential improvement by using it.

## Design practises
* Elements should be optimized in each direction: performance, styles, accessibility, SEO, etc.

## Styling practises
* Use tailwind classes when possible.
* Elements should be responsive to work with every device screen size. Remember about tailwind class.
* Style all elements for a light and dark theme by using tailwind classes.

## Code practises
* Use the best security practices where possible like:
    * Automatic XSS protection
    * CSP,
    * Strict Contextual Escaping,
    * CSRF Protection,
    * Secure Channel Communication (like HTTPS, WSS, etc) in the PROD environment,
    * Avoid Sensitive Data Leakage by not logging and exposing secrets, tokens or sensitive data.
    * Security Headers Integration by implementing headers such as X-Frame-Options, Referrer-Policy, and consider X-XSS-Protection for additional browser-level defense.
    * Be compliant with every OWASP Top 10.
* Use enums in TypeScript.

## Angular framework practices
* Use declarative template syntax like: @if, @for, etc. instead of directives like: *ngIf, *ngFor.
* Prefer inject() over constructor.
* Prefer functional hooks like: effect(), afterNextRender(), afterEveryRender(), destroy() than lifecycle hooks from interfaces like: OnInit, AfterViewInit, AfterViewChecked, OnDestroy.
* Use signals like signal<type>(), computed<type>(), effect().
* Use input<type>(), output<type>(), model<type>() instead of @Input(), @Output(), NgModel (two-way binding).
* Prefer input.required() than input if it must be passed to the component.
* For dynamical forms prefer strict typed FormArray(s) and FormGroup(s).
* Use reactive forms with NonNullableFormBuilder when possible. use validation and validation groups and appropriate html attributes for validation.
* Prefer pure over impure filters.
* Use @Injectable() with providedIn: 'root' when it gives benefits.
* Use @Component() with standalone: true when it gives benefits.
* Avoid @NgModule(), instead use @Component(), Environment providers.
* Use host over host binding insite component or directive declaration.
* Use viewChild and viewChildren over @ViewChild and @ViewChildren.
* Use templates when the component is meant to be highly customizable
* Prefer using #field instead of a private keyword when possible. For elements shared with the template use a protected keyword (with @hidden additionally where it makes sense).
* Mark Subcomponents for components @internal when they are intended to be used only inside the component.
* Use optimized attributes and directives over standard ones.
* Add mocked data for each component that needs input data like tables, lists, etc.
* Use lazy routes where applicable, and fn guards for authenticated routes.
* Prefer functional declaration of things like: HttpInterceptorFn, CanActivateFn if stateless.

## Angular libraries practises
* Use a singular global store with nx signal store, reducers, events and Dispatcher from @ngrx/signals/events. Even appropriate use event groups.
* Always use i18n (ng-translate) for all texts that will be displayed for the users (apart from the input data if not applicable). Generate all translations in the json files for en-GB, en-US, pl-PL.
* Remember about defining zod schemas for input data. use z.infer<type> to create a type for input data.

## Design practises
* Use flat design with material design (color palette most recommended by Google as possible)
* UI should be intuitive for humans as much as possible.
* Accessibility First: Ensure full WCAG 2.2 compliance: clear contrast, semantic HTML, keyboard and screen reader support. Design for all users, not just averages.

## Testing instructions
* Use jest and jest-dom instead of karma and jasmine for tests. Write test for scripts to cover them.

## PR instructions
- Title format: [<task_ticket_id>] <Title - conventional commit>
- Always run `pnpm lint` and `pnpm test` before committing.