```mermaid
block-beta
  columns 5
  Left["Left Module"]:1 space:3 TopRight["Top Right Module"]:1
  space:1 space:3 BottomRight["Bottom Right Module"]:1

  Left -- " " --> TopRight
  Left -- " " --> TopRight
  Left -- " " --> TopRight
  TopRight -- " " --> Left
  TopRight -- " " --> Left

  Left -- " " --> BottomRight
  Left -- " " --> BottomRight
  Left -- " " --> BottomRight
  Left -- " " --> BottomRight
  Left -- " " --> BottomRight
  BottomRight -- " " --> Left
  BottomRight -- " " --> Left

  style Left fill:#eef0f2,stroke:#9aa3ab,stroke-width:2px
  style TopRight fill:#e3eeff,stroke:#5d9cec,stroke-width:2px
  style BottomRight fill:#dcf2e3,stroke:#52b765,stroke-width:2px
