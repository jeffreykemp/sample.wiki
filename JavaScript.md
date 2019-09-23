### Show a "Share Link" on an APEX page

1. Add this somewhere on the page (could be in a region, item or report):

       <span class="sharelink">&APP_ALIAS.</span>

2. Add this to **Execute when Page Loads**

       $(".sharelink").each(function(){
           this.innerHTML = window.location.origin
                          + window.location.pathname
                          + "?p=" + this.innerHTML;
       });