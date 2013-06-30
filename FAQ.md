### My input / select element doesn't work as expected inside the tab / accordion directive

This is a scoping issue. Many directives from this repository are creating a new scope. This means that your `ngModel` binding gets evaluated in the context of a new, child scope, and not in the context of an original scope. As a quick rule of thumb you should always have a dot as part of your `ngModel` expression. In depth discussion of the topic can be found  here:
* https://github.com/angular/angular.js/wiki/Understanding-Scopes
* http://www.youtube.com/watch?v=DTx23w4z6Kc