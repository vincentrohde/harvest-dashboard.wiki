## Branches

### master
The `master` branch is used as the project's release branch. No development should happen here.

### develop
The `develop` branch is used as a collection for changes that will end up as a new release. In general, new pushes should only come through merging `feature/` or `bug/` branches into `develop`.

### feature/

A `feature/**` branch should be used for the development of a new feature. When the feature is ready, a `Pull Request` into `develop` should be opened.

### bug/

A `bug/**` branch should be used when fixing bug-issues. When the bug is fixed, a `Pull Request` into `develop` should be opened.

## Types files

To prevent cluttering regular files with Typescript declarations (ex. interfaces, types, etc.). they should be moved into a separate file using the `.types` naming. The regular file will then import the `.types` file declarations.

### Example

This is an example for a React component:

```
+ MyComponent
|   + MyComponent.tsx
|   + MyComponent.types.ts
```

```
// MyComponent.types.ts
export interface MyComponentProps {
    title: string;
}
```

```
// MyComponent.tsx

// Types
import { MyComponentProps } from './MyComponent.types';

const MyComponent = ({ title }: MyComponentProps) => <h2>{ title }</h2>;

export default MyComponent;
```

## Workflows

### Github Release Action

The `Github Release Action` workflow is triggered once a new push on `master` happens. This will generate a new minor tag of the project, which will automatically be released.

### Github Patch Action

The `Github Patch Action` workflow is triggered once a new push on `develop` happens. This will generate a new patch tag of the project. This patch tag is not released.

### Deployment

The `Deployment` workflow can be triggered manually or with push to `master`. It will deploy a production-ready version of the project to the server.