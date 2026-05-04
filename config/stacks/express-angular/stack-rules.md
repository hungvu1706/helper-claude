# Express + Angular Stack Rules

## Stack

- **Server**: Node.js + TypeScript + Express 4 (SSR via Nunjucks templates)
- **DI (Server)**: Intravenous (IoC container, local package)
- **Templates**: Nunjucks (server-side rendering)
- **Angular 2+ (modern)**: `@angular/core` — `static/modules/src/angular/`
- **AngularJS 1.x (legacy)**: `static/sources/scripts/angular/` — no new development
- **React**: Some entry points in `static/modules/src/@entries/`
- **Build**: Grunt + Webpack (Angular 2+ and React bundles)
- **Testing**: Jest + ts-jest (server), jest-preset-angular (Angular modules)
- **Linter**: ESLint + TypeScript ESLint
- **Formatter**: Prettier

## Git

- **Base branch:** `master`
- **Branch naming:** `feature/{ticket}-{slug}`, `fix/{ticket}-{slug}`

## Commands

```bash
# Install dependencies
./npmInstall.sh

# Development server (Express + live reload)
grunt concurrent:dev

# Full build
grunt default

# Production build
grunt prepare-package

# Testing (server-side TypeScript)
npm test                # ts-jest, ignores /static/
npm run test:cov        # with coverage

# Testing (Angular 2+ modules)
cd static/modules
npx jest -c jest-angular.config.js

# Testing (React modules)
cd static/modules
npx jest -c jest-react.config.js

# Linting
npm run lint            # ESLint
./applyPrettier.sh      # Prettier

# Build Angular/React bundles
cd static/modules
npx webpack --config webpack.config.js --mode development
npx webpack --config webpack.config.js --mode production
```

## Architecture

### Server Layer (Express SSR)

```
controllers/       ← Express route handlers — receive req, call pagelogic
pagelogics/        ← Page-level business logic — orchestrate multiple services
services/          ← External API integration (auth, payment, geocoding…)
models/            ← TypeScript models and API clients
views/             ← Nunjucks templates for SSR
presenters/        ← Transform API data → view models
forms/             ← Form validation and processing
helpers/           ← Utility functions, template helpers
```

**Request flow:**
```
HTTP Request → Controller → PageLogic → Service(s) → Backend API
                                      ↓
                         Presenter → View (Nunjucks) → HTTP Response
```

### Client Layer (static/)

```
static/
├── modules/src/           ← Modern code (Angular 2+, React) — develop here
│   ├── @entries/          ← Webpack entry points (bundles)
│   ├── angular/           ← Angular 2+ NgModules and components
│   │   ├── <feature>/
│   │   │   ├── components/
│   │   │   ├── services/
│   │   │   └── <feature>.module.ts
│   │   ├── shared/        ← Shared pipes, directives, error handlers
│   │   └── curama-api/    ← API service layer
│   └── react/             ← React components
└── sources/scripts/angular/   ← AngularJS 1.x LEGACY — read-only
```

## Implementation Patterns

### Adding a new Express controller + pagelogic

```typescript
// controllers/reservationController.ts
import { Request, Response } from 'express';

export function show(req: Request, res: Response): void {
  const logic = container.get<ReservationPageLogic>(ReservationPageLogic);
  logic.show(req.params.id)
    .then(data => res.render('reservation/show', data))
    .catch(err => res.status(500).render('error', { err }));
}
```

```typescript
// pagelogics/reservationPageLogic.ts
export class ReservationPageLogic {
  constructor(
    private reservationService: ReservationService,
    private userService: UserService,
  ) {}

  async show(id: string) {
    const [reservation, user] = await Promise.all([
      this.reservationService.findById(id),
      this.userService.current(),
    ]);
    return { reservation, user };
  }
}
```

**Intravenous DI** — register classes in the container:
```typescript
// Follow existing container setup pattern — register new pagelogics/services
container.register('ReservationPageLogic', ReservationPageLogic)
  .asSingleton();
```

### Adding an Angular 2+ module

Structure: one directory per feature under `static/modules/src/angular/`:

```typescript
// static/modules/src/angular/my-feature/my-feature.module.ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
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

```typescript
// static/modules/src/angular/my-feature/components/my-feature.component.ts
import { Component, OnInit, Input } from '@angular/core';
import { MyFeatureService } from '../services/my-feature.service';

@Component({
  selector: 'my-feature',
  template: `<div>{{ data }}</div>`,
})
export class MyFeatureComponent implements OnInit {
  @Input() featureId: string;
  data: any;

  constructor(private service: MyFeatureService) {}

  ngOnInit(): void {
    this.service.fetch(this.featureId).subscribe(d => this.data = d);
  }
}
```

### Adding a Webpack entry point

Add to `angularEntries` or `reactEntries` in `static/modules/webpack.config.js`:

```javascript
const angularEntries = {
  myFeature: './src/@entries/my-feature/my-feature.bundle.ts',
  // ...existing
};
```

Then create the bundle file:
```typescript
// static/modules/src/@entries/my-feature/my-feature.bundle.ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { MyFeatureModule } from '../../angular/my-feature/my-feature.module';

platformBrowserDynamic().bootstrapModule(MyFeatureModule);
```

### Do NOT add to AngularJS 1.x

The `static/sources/scripts/angular/` directory is **legacy** (AngularJS 1.x + RequireJS). Do not add new features there — use Angular 2+ in `static/modules/src/angular/` instead.

## Testing

### Server tests (Jest + ts-jest)

Located alongside source in `test/` directories. Run from `curama-frontend/` root:

```typescript
// test/pagelogics/reservationPageLogic.test.ts
import { ReservationPageLogic } from '../../pagelogics/reservationPageLogic';

describe('ReservationPageLogic', () => {
  let logic: ReservationPageLogic;
  let mockService: jest.Mocked<ReservationService>;

  beforeEach(() => {
    mockService = { findById: jest.fn() } as any;
    logic = new ReservationPageLogic(mockService);
  });

  it('returns reservation data', async () => {
    mockService.findById.mockResolvedValue({ id: '1', status: 'active' });
    const result = await logic.show('1');
    expect(result.reservation.status).toBe('active');
  });
});
```

### Angular module tests (jest-preset-angular)

Located in `static/modules/src/angular/<feature>/**/*.spec.ts`:

```typescript
// static/modules/src/angular/my-feature/components/my-feature.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MyFeatureComponent } from './my-feature.component';
import { MyFeatureService } from '../services/my-feature.service';
import { of } from 'rxjs';

describe('MyFeatureComponent', () => {
  let component: MyFeatureComponent;
  let fixture: ComponentFixture<MyFeatureComponent>;
  let mockService: jest.Mocked<MyFeatureService>;

  beforeEach(() => {
    mockService = { fetch: jest.fn().mockReturnValue(of({ data: 'test' })) } as any;

    TestBed.configureTestingModule({
      declarations: [MyFeatureComponent],
      providers: [{ provide: MyFeatureService, useValue: mockService }],
    });
    fixture = TestBed.createComponent(MyFeatureComponent);
    component = fixture.componentInstance;
  });

  it('fetches data on init', () => {
    component.featureId = '1';
    fixture.detectChanges();
    expect(mockService.fetch).toHaveBeenCalledWith('1');
  });
});
```

### Coverage targets:

- Server pagelogics (business logic): > 70%
- Angular services: > 60%
- Angular components: > 50%
- Express controllers: > 40%

## Code Review Checklist

| Area | Check |
| --- | --- |
| Server | Controllers only handle routing — no business logic, delegate to pagelogic |
| Server | PageLogics orchestrate services, no direct DB access |
| TypeScript | `noImplicitAny: false` but avoid untyped where possible; `strictNullChecks: true` |
| Angular | NgModule declared components registered in `declarations`, services in `providers` |
| Angular | Use `OnPush` change detection for performance on large lists |
| Angular | Observables unsubscribed on `ngOnDestroy` or use `async` pipe |
| React | Functional components with hooks (no class components in new code) |
| Build | New entry points registered in `webpack.config.js` |
| Legacy | No new code added to `static/sources/scripts/angular/` (AngularJS 1.x) |
| Testing | Server tests use ts-jest; Angular tests use jest-preset-angular |
| Security | No API keys or secrets in TypeScript client code |
| Nunjucks | Template XSS: use `| e` escape filter for user-generated content |

## Debug Patterns

**Common root causes by symptom:**

| Symptom | Likely cause |
| --- | --- |
| Express 500 on page load | Unhandled promise rejection in pagelogic — add try/catch |
| Nunjucks template error | Variable undefined — check `| default('')` or conditional |
| Angular build error | `@NgModule` declarations not matching — check imports vs declarations |
| Angular runtime error | Service not in `providers` of NgModule or root |
| Webpack bundle not updated | Run `npx webpack --config webpack.config.js --mode development` |
| Jest fails Angular test | Missing `TestBed.configureTestingModule` setup or wrong preset |
| TS compile error | Run `npx tsc --noEmit` to see all type errors before build |
| Intravenous DI error | Class not registered in container or wrong token name |

**Investigation tools:**

```bash
# TypeScript check (no emit)
npx tsc --noEmit

# Check Express routes registered
grep -r "router\.\(get\|post\|put\|delete\)" controllers/

# Check Nunjucks template variables
grep -r "res\.render" controllers/ | grep "show\|index"

# Webpack bundle analysis
cd static/modules
npx webpack --config webpack.config.js --mode development --stats verbose
```
