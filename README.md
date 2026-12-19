# Müslim Yılmaz

Senior Frontend Engineer focused on Angular, TypeScript, NgRx and RxJS, with an emphasis on frontend architecture, performance, testing and maintainable delivery.

I build and maintain [FrontendAtlas](https://frontendatlas.com), an independent frontend interview-preparation and hands-on practice platform.

## What I work on

- Angular change detection and signals, including the move to `OnPush` by default in Angular 22
- RxJS concurrency in UI flows: cancellation, ordering and race conditions
- Frontend testing and performance budgets

## Selected Open Source Contributions

- [Angular — Describe the automatic `Eager` migration in the v22 update guide](https://github.com/angular/angular/pull/72028): explained that `ng update` adds `ChangeDetectionStrategy.Eager` to components without a `changeDetection` setting when `OnPush` becomes the default, and what to do when updating without it.
- [ESLint — Clarify `eqeqeq` suggestion behavior](https://github.com/eslint/eslint/pull/21256): documented when an equality suggestion can change runtime behavior and added supporting MDN guidance.
- [Preact — Clarify keyed Fragment reconciliation](https://github.com/preactjs/preact-www/pull/1394): explained how stable Fragment keys preserve group identity during reordering while keeping the v10 and v11 guides aligned.
- [Web Almanac — Turkish translation of the 2025 Third Parties chapter](https://github.com/HTTPArchive/almanac.httparchive.org/pull/4556): translated HTTP Archive's annual chapter on third-party code for Turkish readers ([published chapter](https://almanac.httparchive.org/tr/2025/third-parties)).

## Security

- [Open UI — GitHub App tokens exposed in Netlify-built pages](https://github.com/openui/open-ui/issues/1560): reported privately that the site's "Last Updated" links embedded a short-lived GitHub App installation token on every Netlify build; the maintainer fixed it the same day, revoked the exposed tokens and credited the disclosure publicly.

## Writing

- [When Component Tests Fail Before the First Assertion](https://www.softwaretestingmagazine.com/knowledge/when-component-tests-fail-before-the-first-assertion/) (Software Testing Magazine, November 2026): how to separate module, DOM and application errors when component tests break before any assertion runs, drawn from moving an Angular test suite to Vitest.
