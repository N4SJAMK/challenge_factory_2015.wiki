
# Challenges on table..


## CONTRIBOARD: Growth, Development, Deployment and Testing

  * DevOps in practice (JAMK)
  * Contriboard Development & Deployment (JAMK)
  * Contriboard porting on micro service platform (Digia)
  * Model Based regression testing in practice (QAutomate & fMBT)
  * Enhancing Contriboard visibility
  * Twitter+ Facebook + Linkedin  ?
  * How to get more fans ?  

## COROLLA: Corolla enhancements 

  * Testlink  (Github integration)
  * Robot Framework online tester & hubot integration
  * JENKINS 




### Contriboard Development Challenges
  - Make user aware of what's happening
    - Show a stream of Events
      - It should be possible to 'rollback' to a state, client only?
    - Show user activity more clearly
  - Improve the routing of the application
    - The application is just a function of its state, the routing should reflect that.
  - After the above has been implemented, we could implement a 'presentation' view for the board, presenting the tickets in a small 'presentation' of sorts. Think something like ... [] .. [ ] .. [] ... 
  - IE9+ Support
  - Localization - i18n
    - This should be fairly trivial to implement
  - Help "Layer" / "Overlay" / Whatever
    - The user should be able to click a button or something which would toggle on an overlay that shows information on the various interactables in the application. This overlay can change from view to view.
  - Export in some arbitrary plaintext format.
  - Zooming in the application should be possible with iScroll.
  - Markdown support.
  - Change size of the board.
  - For backend implementing various schema enhancements is a relatively big priority
    - If we have to edit, or even redesign some of the schemas we need to be able to run some sort of conversion scripts against our DB so that existing data does not break.

### Contriboard Testing Challenges 
  - Automated Browser Testing
    - Especially on IE, do we need to use something like BrowserStack?
  - React Component testing, JSDOM?
    - Components are just a function of their props and state, and we should really try and cut down on the state on these components, so we can have more 'pure' components.

