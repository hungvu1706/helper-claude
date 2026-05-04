---
name: ck:frontend-development-express-angular
description: Build Express SSR + Angular 2+ + React frontend. Use for controllers/pagelogics (Express), Angular NgModules, React entry points, Nunjucks templates, Webpack bundles, and Jest testing.
license: MIT
version: 1.0.0
argument-hint: "[layer] [task]"
---

# Frontend Development Skill (Express + Angular)

## When to Use

- Adding or modifying Express controllers and pagelogics
- Building Angular 2+ NgModules and components in `static/modules/src/`
- Adding React components or new Webpack entry points
- Modifying Nunjucks templates in `views/`
- Writing Jest tests (server or Angular)
- Debugging build or TypeScript issues

## Layer Quick Reference

| Layer | Where | Purpose |
|-------|-------|---------|
| Express controllers | `controllers/` | Route handling only |
| Page logic | `pagelogics/` | Orchestrate services for a page |
| Services | `services/` | External API calls |
| Presenters | `presenters/` | Data → view model transform |
| Nunjucks templates | `views/` | SSR HTML output |
| Angular 2+ | `static/modules/src/angular/` | Interactive UI modules |
| React | `static/modules/src/@entries/` | React bundle entry points |
| **Legacy (read-only)** | `static/sources/scripts/angular/` | AngularJS 1.x — no new code |

## Adding a New Page

### 1. Controller (routing only)

```typescript
// controllers/myPageController.ts
export function index(req: Request, res: Response): void {
  const logic = container.get<MyPageLogic>(MyPageLogic);
  logic.index(req)
    .then(viewData => res.render('my-page/index', viewData))
    .catch(err => next(err));
}
```

### 2. PageLogic (orchestration)

```typescript
// pagelogics/myPageLogic.ts
export class MyPageLogic {
  constructor(
    private myService: MyService,
    private userService: UserService,
  ) {}

  async index(req: Request) {
    const [items, user] = await Promise.all([
      this.myService.list(),
      this.userService.getFromSession(req),
    ]);
    return { items, user };  // passed to Nunjucks template as-is
  }
}
```

### 3. Nunjucks template

```html
<!-- views/my-page/index.njk -->
{% extends "layout/base.njk" %}
{% block content %}
  <h1>{{ title | e }}</h1>
  {% for item in items %}
    <div class="item">{{ item.name | e }}</div>
  {% endfor %}
{% endblock %}
```

**Always escape user-generated content with `| e`.**

## Adding an Angular 2+ Feature Module

### 1. Create the module directory

```
static/modules/src/angular/<feature-name>/
├── components/
│   └── <feature>.component.ts
│   └── <feature>.component.spec.ts
├── services/
│   └── <feature>.service.ts
└── <feature>.module.ts
```

### 2. NgModule definition

```typescript
// static/modules/src/angular/my-feature/my-feature.module.ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { CuramaApiModule } from '../curama-api/curama-api.module';
import { MyFeatureComponent } from './components/my-feature.component';
import { MyFeatureService } from './services/my-feature.service';

@NgModule({
  imports: [CommonModule, CuramaApiModule],
  declarations: [MyFeatureComponent],
  exports: [MyFeatureComponent],
  providers: [MyFeatureService],
})
export class MyFeatureModule {}
```

### 3. Entry point + Webpack registration

```typescript
// static/modules/src/@entries/my-feature/my-feature.bundle.ts
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { MyFeatureModule } from '../../angular/my-feature/my-feature.module';

if (process.env.NODE_ENV === 'production') enableProdMode();
platformBrowserDynamic().bootstrapModule(MyFeatureModule);
```

Add to `angularEntries` in `static/modules/webpack.config.js`:
```javascript
const angularEntries = {
  myFeature: './src/@entries/my-feature/my-feature.bundle.ts',
};
```

### 4. Embed in Nunjucks template

```html
<!-- views/my-page/index.njk -->
<my-feature feature-id="{{ featureId }}"></my-feature>
<script src="/static/modules/my-feature.bundle.js"></script>
```

## Angular Service Pattern (HTTP)

```typescript
// Use CuramaApiModule's services for shared API calls
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable()
export class MyFeatureService {
  constructor(private http: HttpClient) {}

  fetch(id: string): Observable<MyData> {
    return this.http.get<MyData>(`/api/my-feature/${id}`);
  }

  save(data: MyData): Observable<MyData> {
    return this.http.post<MyData>('/api/my-feature', data);
  }
}
```

## React Entry Point Pattern

```tsx
// static/modules/src/@entries/my-react-feature/my-react-feature.bundle.tsx
import React from 'react';
import ReactDOM from 'react-dom';
import { MyReactFeature } from '../../react/my-react-feature/MyReactFeature';

const el = document.getElementById('my-react-root');
if (el) {
  ReactDOM.render(<MyReactFeature />, el);
}
```

Add to `reactEntries` in `webpack.config.js`:
```javascript
const reactEntries = {
  myReactFeature: './src/@entries/my-react-feature/my-react-feature.bundle.tsx',
};
```

## Key Rules

- **Controllers = routing only.** Business logic goes in pagelogics.
- **No new AngularJS 1.x code.** All new Angular work goes in `static/modules/src/angular/`.
- **Escape templates.** Always use `| e` filter for user content in Nunjucks.
- **Unsubscribe Observables.** Use `async` pipe in templates or `ngOnDestroy` + `subscription.unsubscribe()`.
- **TypeScript strict nulls.** `strictNullChecks: true` is set — handle `undefined`/`null` explicitly.
- **Test Angular with jest-preset-angular.** Run from `static/modules/` with the Angular config.
