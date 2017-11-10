List of the jQuery features used by FullCalendar.

### $.isPlainObject(o)
### $.isArray(o)
    Array.isArray(arr);
### $.isFunction(o)
### $('selector').data('string')
### $('selector').data('string', value)
### $('selector').removeData('string')
### $('html').prependTo(elem)
### $('html').appendTo(elem)
### $('selector').prepend(elem)
### $('selector').append(elem)
    parent.appendChild(elem);
### $('selector').remove()
    el.parentNode.removeChild(el);
### $('selector').width()
### $('selector').height()
### $('selector').parent()
### $('selector').css({width: '100%', ...})
### $('selector').addClass('class');   
    if (el.classList)
      el.classList.add(className);
    else
      el.className += ' ' + className;`
### $('selector').on('click.fc', 'a[data-goto]', (ev) => {})
### $('selector').removeClass('class')
### $('selector').hasClass('class')
### $('selector').toggleClass('class', bool)
### $('selector').off('click.fc')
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
### $(window).resize(...)
### $(window).unbind('resize', this.windowResizeProxy)
### $.each(o, function(n,f) {})
### $.extend({}, proto)
    Object.Assign({}, proto) //Polyfill required for IE
### $('selector').not('.class')
### $('selector').find('h2')
### $('selector').text(text)
### $.ajax(...)
### $.Deferred()
### $.grep(v, function(source) {})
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
### $('selector').offsetParent()
### $('selector').parents()


Most of the jQuery alternatives are from http://youmightnotneedjquery.com/
