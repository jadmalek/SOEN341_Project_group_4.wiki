The following includes the architecture recovered from the Wikipedia android application. Upon analysis of the code, the team decided that the app/src/main/org/wikipedia subdirectory was critical for said architecture recovery and will be the subject for changes throughout the project.
   
[Class Diagrams](#class-diagrams)  

[Component Diagrams](#component-diagrams)  

## Class Diagrams

Only the class diagrams for the wikipedia/main, wikipedia/feed/onthisday, and wikipedia/notifications subdirectories were constructed as they will be altered for downstream feature implementations.

### main Class Diagram
![mainClassDiagram](https://imgur.com/GJwVYt0.png)

### onthisday Class Diagram
![OnThisDayClassDiagram](https://i.imgur.com/DAiUVAj.png)

### notifications Class Diagram
![notificationsClassDiagram](https://imgur.com/ndSlVAd.png)

## Component Diagrams

This is a holistic view of the main components within the aforementioned wikipedia subdirectory that the team decided were important to illustrate and are likely to be modified for the implementation of new features.
### Component Diagram of Main Components

![OverallComponentDiagram](https://imgur.com/5S5hhpP.png)

Of said main components, the individual component diagrams for the notifications, feed/onthisday, settings, bridge, concurrency, media, and util components were constructed and displayed below 

### notifications Component Diagram
![NotificationsComponentDiagram](https://imgur.com/U47Bk4o.png)

### feed/onthisday Component Diagram
![ComponentDiagram](https://imgur.com/7Dk5ihM.png)

### settings Component Diagram
![SettingsComponentDiagram](https://imgur.com/ki5TDuV.png)

### bridge & concurrency Component Diagrams
![BridgeAndConcurrencyComponentDiagram](https://imgur.com/n4YbZP9.png)

### media Component Diagram
![MediaComponentDiagram](https://imgur.com/b4MTeZs.png)

### util Component Diagram
![UtilComponentDiagram](https://imgur.com/Tvv5agj.png)