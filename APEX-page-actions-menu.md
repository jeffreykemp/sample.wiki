1. Create a List (Shared Components)

   * Set target to URL: `javascript:apex.event.trigger(document,'menuAction','DOSOMETHING')`

2. Create a List region on the page

   * Position: Content Body
   * Template: Blank with Attributes
   * Static ID: `actions`

3. Create a Button on the page

   * CSS Classes: `js-menuButton`
   * Icon: `a-Icon icon-menu-drop-down`
   * Custom Attributes: `data-menu="actions_menu"`

4. Create a Dynamic Action on the page

   * Event: Custom
   * Custom Event: `menuAction`
   * Selection Type: JavaScript Expression
   * JavaScript Expression: `document`
   * True Action: Execute JavaScript Code
     `apex.page.submit({request:this.data,showWait:true});`