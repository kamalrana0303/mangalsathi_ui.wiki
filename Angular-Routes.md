```mermaid
flowchart LR
  App[App Component]
  Landing[Landing Page]
  Home[Home Page]
  Router[Angular Router]
  MenuBridge[MenuBridge Service]
  Portal[ComponentPortal]

  App -->|renders via router-outlet| Router
  Router -->|'/'| Landing
  Router -->|'/home'| Home
  Home -->|sets menu portal| MenuBridge
  Landing -->|no portal| MenuBridge
  MenuBridge -->|creates ? portal| Portal