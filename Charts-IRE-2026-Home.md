Declarations and values

```mermaid
flowchart LR
 
M["Montreal Declaration"]
A["Asilomar Principles"]
E["EU Trustworthy AI"]
U["UNESCO Recommendation<br/>on the Ethics of AI"]
I["IEEE Global Initiative"]
P["AI for People"]
 
V(("Shared Responsible<br/>AI Values"))
 
M --> V
A --> V
E --> V
U --> V
I --> V
P --> V
 
V --> H["Human Agency"]
V --> F["Fairness & Justice"]
V --> W["Wellbeing"]
V --> T["Transparency"]
V --> AC["Accountability"]
V --> PR["Privacy"]
V --> IN["Inclusiveness"]
 
%% Frameworks / declarations
classDef framework fill:#EAF7F0,stroke:#8FBFA3,color:#31443A,stroke-width:1.5px;
 
%% Central node
classDef central fill:#F7F3ED,stroke:#8A8A8A,color:#333333,stroke-width:2px;
 
%% Values
classDef value fill:#F3ECFF,stroke:#C4B0E8,color:#4A4458,stroke-width:1.5px;
 
class M,A,E,U,I,P framework;
class V central;
class H,F,W,T,AC,PR,IN value;
 
linkStyle default stroke:#BDBDBD,stroke-width:1.5px;
```mermaid