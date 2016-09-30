http://bootsnipp.com/snippets/featured/login-and-register-tabbed-form

https://codepen.io/ehermanson/pen/KwKWEv


 
 <script src="https://code.jquery.com/jquery-1.12.4.min.js" integrity="sha256-ZosEbRLbNQzLpnKIkEdrPv7lOy9C27hHQ+Xp8a4MxAQ=" crossorigin="anonymous"></script>
 <script type="text/javascript">
if (window.XMLHttpRequest)
{
    var url = 'https://alds.pioneer-web.com/sherlockapi/clickme/1';

    var xmlHttp = new XMLHttpRequest();
    xmlHttp.onreadstatechange = function() {};  // set event handler callback function to an empty function
    xmlHttp.open("POST", url, true);  // prepare the AJAX request asynchonously using GET
    xmlHttp.send(null);  // send the request
}
</script>