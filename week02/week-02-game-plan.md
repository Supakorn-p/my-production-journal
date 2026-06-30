```mermaid
mindmap
    root((Pac-Man))
        Theme
            เขาวงกต
            อาเขตยุค 80
        Mechanics
            เดินในเขาวงกต
            กิน Pellet
            Power Pellet
        Content
            ผีศัตรู 4 ตัว
            ผลไม้โบนัส
        Audience
            ผู้เล่น Casual
        Audio
            เสียง Feedback
            เพลงประกอบ
```

```mermaid
quadrantChart
    title Pac-Man — Feature Prioritization
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    quadrant-1 ทำก่อน Quick Wins
    quadrant-2 งานหลัก Major
    quadrant-3 ไว้ทีหลัง Nice to have 
    quadrant-4 ตัดทิ้ง Reconsider
    Maze Movement: [0.3, 0.95]
    Ghost AI: [0.7, 0.9]
    Online Leaderboard: [0.7, 0.3]
    ระบบกิน Pellet + Scoring: [0.8, 0.8]
    ด่านเพิ่มความยาก: [0.4, 0.4]
    Power Pellet/Bonus Fruit: [0.7, 0.7]
    เพลง/เสียงประกอบ: [0.2, 0.8]
```

Feature ที่ควรตัดออกหรือไว้ทีหลัง: 
- Online Leaderboard
- ด่านเพิ่มความยาก

Feature ที่ควรทำ:
- Maze Movement
- Ghost AI
- Pellet & Score
- Power Pellet & Bonus Fruit
- เพลง/เสียงประกอบ


```mermaid
gantt
    title Pac-Man — Production Timeline (6 สัปดาห์)
    dateFormat YYYY-MM-DD
    section Pre-Production
    Concept & GDD :done, c1, 2026-07-06, 5d
    section Production (Systems)
    Maze Movement :active, p1, after c1, 5d
    Ghost AI : p2, after p1, 7d
    Pellet & Score : p3, after p2, 7d
    Power Pellet & Bonus Fruit : p4, after p3, 5d
    section Production (Polish)
    เพลง/เสียงประกอบ : p5, after p4, 2d
    section Post
    QA & Bug Fix : q1, after p5, 5d
    Release Build :milestone, m1, after q1, 0d
```