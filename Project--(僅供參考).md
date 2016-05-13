* Survey
* Brainstorming
* Sprint Cycle
    1. Sprint Planning Meeting
        * 目的: 產生一份 sprint backlog（包含每個 story 細分之後的施工項目）讓 Developers 可以開工。
        * 進行方式:
            * Step 1. 估計 Story Point
                * 逐一詳細介紹這個 sprint 要施工的每一個 stories
                * Developers 對於 stories 內容不了解一定要發問。
                * Developers 開始估計每一個 story 的 story point
            * Step 2. 估計 Task Point
                * 寫出每一個 story 的施工項目（task）
                    * 設計 UI Flow、實做 UI 程式
                    * Class Diagram
                    * Data Schema & Data Structure
                    * 寫 Data Access Object
                    * 寫自動化功能測試
                * 估算完成每一個 task 所需的時間（以小時為單位）
                * Developers 先認領一下要施工的 tasks。
            * Step 3. 整理 stories 與 tasks 到 專案管理系統
    2. Sprint Review Meeting
        * 目的: 輪流 Demo 這個 Sprint 要完成的 Story
            * Step 1. Show How It Works
            * Step 2. Show The Test Result
            * Step 3. QA
    3. Retrospective Meeting 許願池
        * Good and Improvement
        * 思考改善的方向
            * 基礎practices達成度
                * 自動化單元測試的line coverage達到多少百分比了？
                    * 如果有寫自動化單元測試但是不知道line coverage多少，那麼可以先從在持續整合系統加上test coverage工具開始改善起。
                    * 假設已經有test coverage，但是line coverage只達到50%，那麼可以把改善目標訂成「將line coverage提升至52%」。                    
                    * 如果line coverage以及到達很高的水準，可以考慮提升branch coverage或是其他各式各樣的code coverage。
                    * 如果自動化單元測試已經做得很好了，那麼團隊有做自動化功能測試嗎？
                    * 除了測試以外還有很多可以改善的基本practices，例如pair programming實施狀況、有沒有導入持續整合、有沒有做到ten-minute build等等。
            * 進階practices達成度
                * shared code
                * single code base
                * daily deployment (continuous delivery)
                * real customer involvement
                * incremental deployment
            * 消除浪費
                * Partially Done Work (In-Process Inventory)
                * Extra Features (Over-Production)
                * Relearning (Extra Processing)
                * Handoffs (Transportation)
                * Task Switching (Motion)
                * Delays (Waiting)
                * Defects (Defects)