# Dependencies
 1. SideNavModule
 2. MatButtonModule

# Properties

```bash
  showFiller = model.required({alias: 'showFiller'});
```


<img width="892" height="180" alt="image" src="https://github.com/user-attachments/assets/3980f652-7690-4503-b0f4-bd91060a2d32" />


```bash
  <!-- app.html-->
  <app>
    <mx-nav>
      <ng-container [ngProjectAs]="slot='header'">...</ng-container>
    </mx-nav>
  </app>
  
  <!--mx-nav.html-->
  <ng-content slot="header"></ng-content>
  
```


