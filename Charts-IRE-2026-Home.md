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
```

-- 
## Data justice flowchart

```mermaid
flowchart LR

    DJ["Data Justice"]

    DL["Digital Literacy"]
    RE["Research Ethics"]
    PA["Participation"]

    VIS["Visibility"]
    ENG["Engagement with<br/>Technology"]
    ND["Non-Discrimination"]

    HR["Human Rights"]
    PAR["Participation"]
    AG["Agency"]
    EMP["Empowerment"]
    SR["Social Responsibility"]

    AR["Access to<br/>Representation"]
    IP["Informational<br/>Privacy"]

    SB["Sharing in Data's<br/>Benefits"]
    AT["Autonomy in<br/>Technology Choices"]

    CB["Ability to<br/>Challenge Biases"]
    PD["Preventing<br/>Discrimination"]

    %% Relationships
    DJ --> DL
    DJ --> RE
    DJ --> PA

    PA --> VIS
    DL --> ENG
    RE --> ND

    VIS --> PAR
    VIS --> HR

    ENG --> PAR
    ENG --> AG

    ND --> EMP
    ND --> SR

    PAR --> AR
    HR --> IP

    PAR --> SB
    AG --> AT

    EMP --> CB
    SR --> PD

    %% Data Justice
    classDef justice fill:#FFF4D6,stroke:#D9B55A,color:#4A412A,stroke-width:1.5px;

    %% Intermediate dimensions
    classDef visibility fill:#F8DCCF,stroke:#D6A18B,color:#5B4338;
    classDef engagement fill:#DDF2EA,stroke:#88B8A6,color:#355548;
    classDef nondis fill:#DDEBFF,stroke:#7AADE6,color:#314A63;

    %% Supporting concepts
    classDef support fill:#F7F7F7,stroke:#BDBDBD,color:#444;

    %% Outcomes / Values
    classDef outcomeVis fill:#FBE5DC,stroke:#D6A18B,color:#5B4338;
    classDef outcomeEng fill:#DFF4EC,stroke:#88B8A6,color:#355548;
    classDef outcomeND fill:#DDEEFF,stroke:#7AADE6,color:#314A63;

    class DJ justice;

    class VIS visibility;
    class ENG engagement;
    class ND nondis;

    class DL,RE,PA,HR,PAR,AG,EMP,SR support;

    class AR,IP outcomeVis;
    class SB,AT outcomeEng;
    class CB,PD outcomeND;

    linkStyle default stroke:#BDBDBD,stroke-width:1.5px;
```