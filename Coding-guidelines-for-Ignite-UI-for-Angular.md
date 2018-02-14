# Components

All component code should be as clean and readable as possible. In order to achieve this, we impose the following guidelines.

1. Keep all templates in separate .html files

    BAD:

      `template: '<div class="ig-list-inner"><ng-content></ng-content></div>'`

    GOOD:

      `templateUrl: 'list-template.html'`

2. Keep all styles in separate .css files
3. Component API methods that invoke behaviors, which complete over time, such as animations, should return promises
4. Comply with [Typescript Coding Guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines) and [Angular Style Guide](https://angular.io/docs/ts/latest/guide/style-guide.html)