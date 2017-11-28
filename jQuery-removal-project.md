List of the jQuery features used by FullCalendar.

Compatiblity level: IE11+

### 1: $.isPlainObject(o)
   * [x] Validated by vulvulune
   * Replacement type: In code (approximate)

    // take this...
    if ($.isPlainObject(a)) {
        //
    }
    else if ($.isArray(a)) {
        //
    }

    // and convert to...
    if (Array.isArray(a)) {
        //
    }
    else if (typeof a === 'object') {
        //
    }

### 2: $.isArray(o)
   * [x] Validated by arshaw
   * Replacement type: In code

    Array.isArray(arr);
### 3: $.isFunction(o)
   * [x] Validated by vulvulune
   * Replacement type: In code

    typeof obj === "function"

### 4: $('selector').data('string')
   * [x] Validated by arshaw
   * Replacement type: In code

    el.dataset.string
### 5: $('selector').data('string', value)
   * [x] Validated by arshaw
   * Replacement type: In code

    el.dataset.string = value
### 6: $('selector').removeData('string')
   * [x] Validated by arshaw
   * Replacement type: In code

    delete el.dataset.string;
### 7: $('html').prependTo(elem)
   * [ ] Validated by arshaw
   * Replacement type: In code

    elem.insertAdjacentHTML('afterbegin', 'html');
### 8: $('html').appendTo(elem)
   * [ ] Validated by arshaw
   * Replacement type: In code

    elem.insertAdjacentHTML('beforeend', 'html');
### 9: $(parent).prepend(elem)
   * [ ] Validated by arshaw
   * Replacement type: In code

    parent.insertBefore(el, parent.firstChild);
### 10: $(parent).append(elem)
   * [ ] Validated by arshaw
   * Replacement type: In code

    parent.appendChild(elem);
### 11: $('selector').remove()
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.parentNode.removeChild(el);
### 12: $('selector').width()
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.width; 
### 13: $('selector').height()
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.height; 
### 14: $('selector').parent()
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.parentNode
### 15: $('selector').css({width: '100%', ...})
   CSS Properties:

     * border
     * border-left-width
     * border-right-width
     * bottom
     * direction
     * display
     * height
     * left
     * margin
     * margin-left
     * margin-right
     * opacity
     * overflow
     * overflow-x
     * overflow-y
     * padding
     * position
     * right
     * top
     * visibility
     * width
     * zIndex
### 16: $('selector').addClass('class');   
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.classList.add(className);`
### 17: $('selector').on('click.fc', 'a[data-goto]', (ev) => {})
   * [X] Validated by vulvulune
   * Replacement type: In code

    el.addEventListener(eventName, function(ev) {
        if (/* somehow test that ev.currentTarget matches a[data-goto] */) {
            //
        }
    });

### 18: $('selector').removeClass('class')
   * [ ] Validated by arshaw
   * Replacement type: In code

     el.classList.remove(className);
### 19: $('selector').hasClass('class')
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.classList.contains(className);
### 20: $('selector').toggleClass('class', bool)
   * [ ] Validated by arshaw
   * Replacement type: In code

      el.classList.toggle(className);
### 21: $('selector').off('click.fc')
   * [X] Validated by vulvulune
   * Replacement type: In code

    el.removeEventListener(eventName, eventHandler);

    // NOTE!::: can't use namespaced events anymore (the .fc part) and MUST specify a function argument. We'll have to tackle these case-by-case and make sure we retain a function handle always.

### 22: $('selector').is(':visible')
    * [ ] Validated by arshaw
    * Replacement type: In code 

    Dépends of the context, the :visible selector is pretty complex. In some case, a test on hidden or visible is enough. 

### 23: $('selector').outerHeight(false)
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.offsetHeight
### 24: $('selector').outerHeight(true) //Includes margin
   * [X] Validated by vulvulune
   * Replacement type: In code

    // Refactor out use of outerHeight(true) !!!
    // Even if we need to change margins -> padding. that's okay.
### 25: $('selector').empty()
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.innerHTML = '';
### 26: $(window).resize(handler)
Shorthand of .on( "resize", handler )
### 27: $(window).unbind('resize', this.windowResizeProxy)
unbind() = off()
### 28: $.each(o, function(n,f) {})
   * [ ] Validated by arshaw
   * Replacement type: In code

    array.forEach(function(item, i){
    });
### 29: $.extend({}, proto)
   * [X] Validated by vulvulune
   * Replacement type: Function

    Object.assign({}, proto)
    // NOTE!::: not supported in IE11 --- will need a util func => Find a polyfill and simplify it beacause in fullcalendar, the first parameter is always `{}`

### 30: $('selector').not('.class')
   * [ ] Validated by arshaw
   * Replacement type: In code
 
    if (!elem.hasClass('class')) { ... }
### 31: $('selector').find('h2')
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.querySelectorAll(selector);
### 32: $('selector').text(text)
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.textContent = text;
### 33: $.ajax(...)
### 34: $.Deferred()
### 35: $.grep(arr, function(source) {})
   * [ ] Validated by arshaw
   * Replacement type: In code

    arr.filter(function(source) {})
### 36: $('selector').closest()
   * [ ] Validated by arshaw
   * Replacement type: Util function

    function(el, selector) {  
      var matchesSelector = el.matches || el.msMatchesSelector; 
       while (el) {  
       if (matchesSelector.call(el,selector)) {  
         return el;  
       } else {  
         el = el.parentNode; 
       }  
     }  
        return false; 
    }; 
### 37: $('selector').children()
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.children
### 38: $('selector').offsetParent()
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.offsetParent || document
### 39: $('selector').parents()
   * [ ] Validated by arshaw
   * Replacement type: In code

   var parent = el.offsetParent || document;
   while (parent)
   {
     /* parent...*/
     parent = parent.offsetParent || document;
   }


Most of the jQuery alternatives are from http://youmightnotneedjquery.com/
