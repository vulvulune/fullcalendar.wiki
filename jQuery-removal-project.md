List of the jQuery features used by FullCalendar.

Compatiblity level: IE11+

### 1: $.isPlainObject(o)
   * [ ] Validated by arshaw
   * Replacement type: Util function

    function isPlainObject(obj) { //From JQuery source code
		var proto, Ctor;

		// Detect obvious negatives
		// Use toString instead of jQuery.type to catch host objects
		if ( !obj || toString.call( obj ) !== "[object Object]" ) {
			return false;
		}
		proto = getProto( obj );
		// Objects with no prototype (e.g., `Object.create( null )`) are plain
		if ( !proto ) {
			return true;
		}

		// Objects with prototype are plain iff they were constructed by a global Object function
		Ctor = hasOwn.call( proto, "constructor" ) && proto.constructor;
		return typeof Ctor === "function" && fnToString.call( Ctor ) === ObjectFunctionString;
	}
### 2: $.isArray(o)
   * [ ] Validated by arshaw
   * Replacement type: In code

    Array.isArray(arr);
### 3: $.isFunction(o)
   * [ ] Validated by arshaw
   * Replacement type: Util function

    return typeof obj === "function" && typeof obj.nodeType !== "number"; //From jQuery source
### 4: $('selector').data('string')
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.dataset.string
### 5: $('selector').data('string', value)
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.dataset.string = value
### 6: $('selector').removeData('string')
   * [ ] Validated by arshaw
   * Replacement type: In code

    delete el.dataset.string;
### 7: $('html').prependTo(elem)
### 8: $('html').appendTo(elem)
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
### 13: $('selector').height()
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
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.addEventListener(eventName, eventHandler);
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
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.removeEventListener(eventName, eventHandler);
### 22: $('selector').is(':visible')
### 23: $('selector').outerHeight(false)
   * [ ] Validated by arshaw
   * Replacement type: In code

    el.offsetHeight
### 24: $('selector').outerHeight(true) //Includes margin
   * [ ] Validated by arshaw
   * Replacement type: Util function

    function outerHeight(el) {
      var height = el.offsetHeight;
      var style = getComputedStyle(el);
      height += parseInt(style.marginTop) + parseInt(style.marginBottom);
      return height;
    }
    outerHeight(el);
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
   * [ ] Validated by arshaw
   * Replacement type: In code

    Object.Assign({}, proto)
### 30: $('selector').not('.class')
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
      var matchesSelector = el.matches || el.matchesSelector || el.msMatchesSelector || el.mozMatchesSelector || el.webkitMatchesSelector || el.oMatchesSelector; 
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






Most of the jQuery alternatives are from http://youmightnotneedjquery.com/
