### Show a "Share Link" on an APEX page

1. Add this somewhere on the page (could be in a region or an item), e.g.:

       <span class="sharelink">&APP_ALIAS.</span>

   or as a report:

       select application_name,
              '<span class="sharelink">' || alias || '</span>' as share_link
       from   apex_applications
       where  application_group = 'LIVE'
       and    a.availability_status like 'Available%'
       order by application_name;

2. Add this to **Execute when Page Loads**

       $(".sharelink").each(function(){
           this.innerHTML = window.location.origin
                          + window.location.pathname
                          + "?p=" + this.innerHTML;
       });