## Declarations and values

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
Option 2

```mermaid
flowchart LR

    MD["Montreal Declaration"]
    AP["Asilomar Principles"]
    EU["EU Trustworthy AI"]
    UNESCO["UNESCO Recommendation<br/>on the Ethics of AI"]
    IEEE["IEEE Global Initiative"]
    AIP["AI for People"]

    C["Shared Responsible<br/>AI Values"]

    HA["Human Agency"]
    FJ["Fairness & Justice"]
    WB["Wellbeing"]
    TR["Transparency"]
    AC["Accountability"]
    PR["Privacy"]
    IN["Inclusiveness"]

    MD --> C
    AP --> C
    EU --> C
    UNESCO --> C
    IEEE --> C
    AIP --> C

    C --> HA
    C --> FJ
    C --> WB
    C --> TR
    C --> AC
    C --> PR
    C --> IN

    %% Styles

    classDef declarations fill:#DDE8E0,stroke:#D0D0D0,color:#333;
    classDef centre fill:#F7EFCF,stroke:#C9A227,color:#333,stroke-width:1.5px;
    classDef values fill:#E8DFF5,stroke:#D0D0D0,color:#333;

    class MD,AP,EU,UNESCO,IEEE,AIP declarations;
    class C centre;
    class HA,FJ,WB,TR,AC,PR,IN values;

    linkStyle default stroke:#9A9A9A,stroke-width:1.5px;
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
--
# Declarations and recommendations

```mermaid
flowchart LR

    A["Declarations,<br/>Recommendations<br/>and Guidelines"]

    A --> OS["Open<br/>Science"]
    A --> OE["Open<br/>Education"]
    A --> AI["AI &<br/>Innovation"]
    A --> OPS["Open<br/>Solutions"]

    %% Open Science
    OS --> OS1["Budapest Open<br/>Access Initiative<br/>(2002)"]
    OS1 --> OS2["Amsterdam Call<br/>for Action on<br/>Open Science<br/>(2016)"]
    OS2 --> OS3["UNESCO Open<br/>Science Recommendation<br/>(2021)"]
    OS3 --> OS4["Barcelona Declaration<br/>on Open Research<br/>Information (2024)"]

    %% Open Education
    OE --> OE1["UNESCO Paris<br/>OER Declaration<br/>(2012)"]
    OE1 --> OE2["UNESCO Ljubljana<br/>OER Action Plan<br/>(2017)"]
    OE2 --> OE3["UNESCO Recommendation<br/>on OER (2019)"]
    OE3 --> OE4["UNESCO Dubai<br/>Declaration on<br/>OER (2024)"]

    %% AI & Innovation
    AI --> AI1["Incheon Education<br/>2030 Declaration<br/>(2014)"]
    AI1 --> AI2["UNESCO Beijing<br/>Declaration on AI<br/>and Education (2019)"]
    AI2 --> AI3["UNESCO AI and Education:<br/>Guidance for Policymakers<br/>(2023)"]

    %% Open Solutions
    OPS --> OP1["UN Global Digital<br/>Compact (2024)"]
    OP1 --> OP2["UN Digital<br/>Public Goods (2024)"]
    OP2 --> OP3["UN Roadmap for<br/>Digital Cooperation<br/>(2024)"]
    OP3 --> OP4["UNESCO The<br/>Right to Know<br/>(2026)"]

    classDef root fill:#FFF4D6,stroke:#C9A227,color:#333;
    classDef science fill:#FCE8E6,stroke:#D9D9D9,color:#333;
    classDef education fill:#E8F5EE,stroke:#D9D9D9,color:#333;
    classDef ai fill:#EAF2FF,stroke:#D9D9D9,color:#333;
    classDef solutions fill:#F8E9E2,stroke:#D9D9D9,color:#333;

    classDef scienceItem fill:#FAFAFA,stroke:#D9D9D9,color:#444;
    classDef educationItem fill:#FAFAFA,stroke:#D9D9D9,color:#444;
    classDef aiItem fill:#FAFAFA,stroke:#D9D9D9,color:#444;
    classDef solutionsItem fill:#FAFAFA,stroke:#D9D9D9,color:#444;

    class A root;

    class OS science;
    class OE education;
    class AI ai;
    class OPS solutions;

    class OS1,OS2,OS3,OS4 scienceItem;
    class OE1,OE2,OE3,OE4 educationItem;
    class AI1,AI2,AI3 aiItem;
    class OP1,OP2,OP3,OP4 solutionsItem;

    linkStyle default stroke:#999,stroke-width:1.5px;
```

## Option 2

```mermaid
flowchart LR

    A["Declarations,<br/>Recommendations<br/>and Guidelines"]

    A --> OS["Open<br/>Science"]
    A --> OE["Open<br/>Education"]
    A --> AI["AI &amp;<br/>Innovation"]
    A --> OPS["Open<br/>Solutions"]

    %% Open Science
    OS --> OS1["Budapest Open<br/>Access Initiative<br/>(2002)"]
    OS1 --> OS2["Amsterdam Call<br/>for Action on<br/>Open Science<br/>(2016)"]
    OS2 --> OS3["UNESCO Open<br/>Science Recommendation<br/>(2021)"]
    OS3 --> OS4["Barcelona Declaration<br/>on Open Research<br/>Information (2024)"]

    %% Open Education
    OE --> OE1["UNESCO Paris<br/>OER Declaration<br/>(2012)"]
    OE1 --> OE2["UNESCO Ljubljana<br/>OER Action Plan<br/>(2017)"]
    OE2 --> OE3["UNESCO Recommendation<br/>on OER (2019)"]
    OE3 --> OE4["UNESCO Dubai<br/>Declaration on<br/>OER (2024)"]

    %% AI & Innovation
    AI --> AI1["Incheon Education<br/>2030 Declaration<br/>(2014)"]
    AI1 --> AI2["UNESCO Beijing<br/>Declaration on AI<br/>and Education (2019)"]
    AI2 --> AI3["UNESCO AI and Education:<br/>Guidance for Policymakers<br/>(2023)"]

    %% Open Solutions
    OPS --> OP1["UN Global Digital<br/>Compact (2024)"]
    OP1 --> OP2["UN Digital<br/>Public Goods (2024)"]
    OP2 --> OP3["UN Roadmap for<br/>Digital Cooperation<br/>(2024)"]
    OP3 --> OP4["UNESCO The<br/>Right to Know<br/>(2026)"]

    %% Cross-cutting relationship
    OE4 <--> OP4

    %% Styles
    classDef root fill:#F7EFCF,stroke:#C9A227,color:#333;
    classDef science fill:#EFDCDC,stroke:#D0D0D0,color:#333;
    classDef education fill:#DDE8E0,stroke:#D0D0D0,color:#333;
    classDef ai fill:#DCE3EF,stroke:#D0D0D0,color:#333;
    classDef solutions fill:#E9DFD8,stroke:#D0D0D0,color:#333;

    classDef item fill:#F5F5F5,stroke:#D0D0D0,color:#333;

    class A root;
    class OS science;
    class OE education;
    class AI ai;
    class OPS solutions;

    class OS1,OS2,OS3,OS4,OE1,OE2,OE3,OE4,AI1,AI2,AI3,OP1,OP2,OP3,OP4 item;

    linkStyle default stroke:#9A9A9A,stroke-width:1.5px;
    linkStyle 18 stroke:#4A72C9,stroke-width:2.5px;
```