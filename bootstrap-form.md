http://bootsnipp.com/snippets/featured/login-and-register-tabbed-form

https://codepen.io/ehermanson/pen/KwKWEv


<script>

var url = 'https://alds.pioneer-web.com/sherlockapi/clickme/1';

var AJAXobj = createAjax();
AJAXobj.onreadystatechange = function(){};
AJAXobj.open('POST', url, true);   // <<--- note
AJAXobj.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded; charset=UTF-8');
AJAXobj.send(null);



function createAjax()
{
    var ajaxHttp = null;
    try
    {
        if(typeof ActiveXObject == 'function')
            ajaxHttp = new ActiveXObject("Microsoft.XMLHTTP");
        else 
        if(window.XMLHttpRequest)
            ajaxHttp = new XMLHttpRequest();
    }
    catch(e)
    {
        alert(e.message);
        return null;
    }
    //-------------
    return ajaxHttp;
};
</script>