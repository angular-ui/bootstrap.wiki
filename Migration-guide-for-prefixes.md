For release 0.14.0 we prefixed all our components. I will expose in here the changes that needs to be done for each component:

### Accordion

* Change: `accordion` for `uib-accordion`.
* Change: `accordion-group` for `uib-accordion-group`.
* Change: `accordion-heading` for `uib-accordion-heading`.

### Alert

* Change: `alert` for `uib-alert`.

### Buttons

* Change: `btn-checkbox` for `uib-btn-checkbox`.
* Change: `btn-radio` for `uib-btn-radio`.

### Carousel

* Change: `carousel` for `uib-carousel`.
* Change: `slide` for `uib-slide`.

### Collapse

* Change: `collapse` for `uib-collapse`.

### Dateparser

* Change: `dateParser` for `UibDateParser`.

### Datepicker

* Change: `datepicker` for `uib-datepicker`.
* Change: `datepicker-popup` for `uib-datepicker-popup`.
* Change: `daypicker` for `uib-daypicker`.
* Change: `monthpicker` for `uib-monthpicker`.
* Change: `yearpicker` for `uib-yearpicker`.

### Dropdown

* Change: `dropdown` for `uib-dropdown`.
* Change: `dropdown-toggle` for `uib-dropdown-toggle`.
* Change: `dropdown-menu` for `uib-dropdown-menu`.
* Change: `keyboard-nav` for `uib-keyboard-nav`.
* Change: all class directive usage to attribute.

### Modal

* Change: `$modal` for `$uibModal`.
* Change: `$modalInstance` for `$uibModalInstance`.
* Change: `modal-transclude` for `uib-modal-transclude`

### Pagination

* Change: `pagination` for `uib-pagination`.
* Change: `pager` for `uib-pager`.

### Popover

* Change: `popover` for `uib-popover`.
* Change: `popover-template` for `uib-popover-template`.
* Change: `popover-html` for `uib-popover-html`.

### Position

* Change: `$position` for `$uibPosition`.

### Progressbar

* Change: `progressbar` for `uib-progressbar`.
* Change: `bar` for `uib-bar`.
* Change: `progress` for `uib-progress`.

### Rating

* Change: `rating` for `uib-rating`.

### Tabs

* Change: `tabset` for `uib-tabset`.
* Change: `tab` for `uib-tab`.
* Change: `tab-heading` for `uib-tab-heading`.

### Timepicker

* Change: `timepicker` for `uib-timepicker`.

### Tooltip

* Change: `tooltip` for `uib-tooltip`.
* Change: `tooltip-template` for `uib-tooltip-template`.
* Change: `tooltip-html` for `uib-tooltip-html`.

### Typeahead

* Change: `typeahead` for `uib-typeahead`.
* Change: `typeahead-highlight` for `uib-typeahead-highlight`.
* Change: `typeahead-match` for `uib-typeahead-match`.


There are also prefixes on controllers, directives and services that were meant to be private. Check the source if you still get some warnings.