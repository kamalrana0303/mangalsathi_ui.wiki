
```mermaid
classDiagram
  class MenuBridge {
    - activeMenuPortal: Signal<Portal<any> | null>
    + setPortal<T,K>(component: Type<T>, data: K): void
    + activeMenuPortal(): ReadonlySignal<Portal<any> | null>
  }

  class ComponentPortal {
    <<external>>
  }

  class Injector {
    <<external>>
  }

  class PORTAL_DATA {
    <<token>>
  }

  MenuBridge --> ComponentPortal : creates
  MenuBridge --> Injector : uses
  MenuBridge --> PORTAL_DATA : provides
