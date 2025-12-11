```mermaid
flowchart TD

    %% レイヤー1：開発システム
    A[レイヤー1：開発システム<br>タスク / デザイン / バグ / マニュアル / ドキュメント]:::layer1

    %% レイヤー3：Command
    B[レイヤー3：Command<br>/generate-task-list<br>/execute-task<br>/design-from-chat<br>/trouble-shoot ...]:::layer3

    %% レイヤー2：Skill
    C[レイヤー2：Skill（専門AI）]:::layer2

    C1[事業スキル<br>- ペルソナ<br>- 企画調査<br>- 企画FB]:::business
    C2[デザインスキル<br>- デザイン専門<br>- 心理学<br>- 認知人間工学]:::design
    C3[開発スキル<br>- コードSP<br>- アーキSP<br>- セキュリティSP<br>- クリエイティブコーダ]:::dev

    C --> C1
    C --> C2
    C --> C3

    %% レイヤー4：ツール
    D[レイヤー4：ツール<br>Claude Code / Cursor]:::layer4

    %% Connections
    A -->|Commandを叩く| B
    B -->|内部でSkillを呼ぶ| C
    C -->|実際の処理を行うツールへ| D

    %% Styles
    classDef layer1 fill:#f8e0ff,stroke:#d77bff,stroke-width:2px,color:#4a0055;
    classDef layer2 fill:#e0f7ff,stroke:#009ac7,stroke-width:2px,color:#00334d;
    classDef layer3 fill:#fff4d1,stroke:#ffb84d,stroke-width:2px,color:#664200;
    classDef layer4 fill:#e6ffe0,stroke:#41c74a,stroke-width:2px,color:#1e4d1e;

    classDef business fill:#ffe6e6,stroke:#ff7373,color:#660000;
    classDef design fill:#e6f0ff,stroke:#6b8cff,color:#001a66;
    classDef dev fill:#e6ffe6,stroke:#73d673,color:#003300;
```