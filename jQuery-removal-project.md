List of the jQuery features used by FullCalendar.

### $.isPlainObject(o)

### $.isArray(o)
    Array.isArray(arr);
### $.isFunction(o)
    return typeof obj === "function" && typeof obj.nodeType !== "number"; //From jQuery source
### $('selector').data('string')
    el.dataset.string //IE11+
    ele.getAttribute('data-string') //Old IE
### $('selector').data('string', value)
### $('selector').removeData('string')
### $('html').prependTo(elem)
### $('html').appendTo(elem)
### $('selector').prepend(elem)
    parent.insertBefore(el, parent.firstChild);
### $('selector').append(elem)
    parent.appendChild(elem);
### $('selector').remove()
    el.parentNode.removeChild(el);
### $('selector').width()
### $('selector').height()
### $('selector').parent()
    el.parentNode
### $('selector').css({width: '100%', ...})
### $('selector').addClass('class');   
    if (el.classList)
      el.classList.add(className);
    else
      el.className += ' ' + className;`
### $('selector').on('click.fc', 'a[data-goto]', (ev) => {})
    el.addEventListener(eventName, eventHandler);
### $('selector').removeClass('class')
    if (el.classList)
      el.classList.remove(className);
    else
      el.className = el.className.replace(new RegExp('(^|\\b)' + className.split(' ').join('|') + '(\\b|$)', 'gi'), ' ');
### $('selector').hasClass('class')
    if (el.classList)
      el.classList.contains(className);
    else
      new RegExp('(^| )' + className + '( |$)', 'gi').test(el.className);
### $('selector').toggleClass('class', bool)
    if (el.classList) {
      el.classList.toggle(className);
    } else {
      var classes = el.className.split(' ');
      var existingIndex = classes.indexOf(className);

      if (existingIndex >= 0)
        classes.splice(existingIndex, 1);
      else
        classes.push(className);

      el.className = classes.join(' ');
    }
### $('selector').off('click.fc')
    el.removeEventListener(eventName, eventHandler);
### $('selector').is(':visible')
### $('selector').outerHeight(false)
    el.offsetHeight
### $('selector').outerHeight(true) //Includes margin
    function outerHeight(el) {
      var height = el.offsetHeight;
      var style = getComputedStyle(el);
      height += parseInt(style.marginTop) + parseInt(style.marginBottom);
      return height;
    }
    outerHeight(el);
### $('selector').empty()
    el.innerHTML = '';
### $(window).resize(handler)
Shorthand of .on( "resize", handler )
### $(window).unbind('resize', this.windowResizeProxy)
unbind() = off()
### $.each(o, function(n,f) {})
    array.forEach(function(item, i){
    });
### $.extend({}, proto)
    Object.Assign({}, proto) //Polyfill required for IE
### $('selector').not('.class')
### $('selector').find('h2')
    el.querySelectorAll(selector);
### $('selector').text(text)
    el.textContent = text;
### $.ajax(...)
### $.Deferred()
Replace with native promises. A polyfill is required for IE
### $.grep(arr, function(source) {})
    arr.filter(function(source) {})
### $('selector').closest()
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
### $('selector').children()
    el.children
### $('selector').offsetParent()
    el.offsetParent || el
### $('selector').parents()


Most of the jQuery alternatives are from http://youmightnotneedjquery.com/
