### Rules: Docking/Deploy - complete support

**Prioirity:** High/Medium

**Description:** At the moment not all rules are supported

**Task:** If deployed ship cannot be placed nowhere due to collisions with another ships - it must be destroyed. If host ship is destroyed - docked ship must be deployed, it gains facedown damage card and cannot attack this round.

**Blocks:** Correct work of docking rule.

### Phases: Decloak subphase

**Prioirity:** Medium

**Description:** At the moment decloak doesn't have UI for mobile devices. Decloak doesn't use pilot skill to determine order.

**Task:** Add UI similiar to mobile battel roll UI. Use separate subphase that use pilot skill, like activation subphase.

**Blocks:** Decloak on mobile devices. Correct decloak if player has 2+ cloaked ships.

### Upgrades: Upgrades that require two slots

**Prioirity:** Medium

**Description:** Upgrades that require two slots are not supported.

**Task:** Add support of upgrades that require two slots. These upgrades also must support two different slots.

**Blocks:** Emperor Palpatine, Bomblet Generator etc

### UI: Mobile UI for bomb-drop when there are few templates

**Prioirity:** Medium/Low

**Description:** Current UI suport only PC

**Task:** Adapt UI to mobile devices, as in Boost action.

**Blocks:** Correct bomb-drop when there are few templates on mobile devices.

### UI: Scale of combat UI

**Prioirity:** Low

**Description:** UI in menu is scaled. UI in battle is not scaled - this cause problems on mobile devices with high resolution of display, for example, it is very complex to select maneuver in maneuver window.

**Task:** Scale interface in combat too. Find how to handle situations with 8x ships with tokens.

**Blocks:** Good UI for mobile devices with high resolution of display.

### Upgrades: Dual upgrades

**Prioirity:** Medium

**Description:** Upgrades that have two sides.

**Task:** Add support of upgrades that have two sides. Select side during setup. Handle discard, flip faceup.

**Blocks:** Intensity, Adaptivity etc

### UI: Better info-messages

**Prioirity:** Medium

**Description:** Current messages are just text on green/red rectangle

**Task:** Change messages to show image and name of card that caused the message. Show something for system messages too.

**Blocks:** Nothing

### Rules: Uncancellable dice

**Prioirity:** Medium

**Description:** Uncancellable dice is not supported

**Task:** Die must have property IsUncancellable. It must be used in damage predicition window and damage calculation methods. AI improvements are needed too.

**Blocks:** Autoblaster turret

### Optimization: Ship models as prefabs

**Prioirity:** Medium/Low

**Description:** Current prefab of ship contains all models of ships

**Task:** Prefab of ship must not have any models. Model of ship must be added to ship from separate prefab that contains only one model.

**Blocks:** Quick loading of battle scene, higher FPS (?)

### Logic: Highlight sources of triggers

**Prioirity:** Low

**Description:** If one trigger can be caused by few ships at the same moment (example: Console Fire at the beginng of Combat Phase) - there is no way to understand what ship caused what trigger.

**Task:** When mouse hover button of trigger in decision window - highlight ship that caused this trigger.

**Blocks:** Nothing

### Logic: Distance measurement

**Prioirity:** Medium

**Description:** When player selects target, distance is measured by arc-type of primary weapon. If ship's primary weapon is in-arc only, then distance is measured from arc event if you plan to shoot with turret.

**Task:** If ship has both in-arc and outside-arc weapons, when enemy ship is seleted for attack - ask first for what type of shot distance is measured.

**Blocks:** Correct distance measurement for ships that have both in-arc and outside-arc weapon.

### Rules: Debris

**Prioirity:** Low

**Description:** At the moment only asteroids are supported.

**Task:** Support debris.

**Blocks:** Debris.

### Phase: Asteroid setup subphase

**Prioirity:** Medium

**Description:** At the moment position of asteroids is static

**Task:** Add asteroid selection in squad builder. Add asteroid setup step. Measure distance between asteroids. Teach AI how to setup asteroids. Add "auto-setup" patterns for quick setup.

**Blocks:** Asteroid setup rule

### Awesomeness: Awesome battle scene

**Prioirity:** Low

**Description:** Current battle scene is a table floating in the space

**Task:** Add alternative battle scene. Use Hoth battle terrain with AT-ATs. Use semi-transparent square instead of playmat. Use ship base projections instead of bases. Replace asteroids by something another (?)

**Blocks:** Nothing

### AI: Barrel Roll / Boost

**Prioirity:** Low

**Description:** AI doesn't know how to do barrel roll / boost and why they can be done.

**Task:** AI must check possible positions of barrel roll / boost, determine benefits and generate priority value for this action. Then, if priority action is highest, perfrom it. See HotAC AI rules to determine priority.

**Blocks:** Better AI

### AI: Plan movement 2 steps ahead

**Prioirity:** Low

**Description:** AI plans movement only 1 turn ahead. It avoids to leave the board, but can move in position when all next movements are off the board.

**Task:** AI must plan 2 turns ahead.

**Blocks:** Better AI

### UI: Show assigned/spent tokens

**Prioirity:** Medium

**Description:** There is no feedback for assigned/spent tokens.

**Task:** Show assigned/spent tokens in the same way as damage is shown

**Blocks:** Nothing

### UI: Notification sound when opponent joins hosted multiplayer game

**Prioirity:** Medium

**Description:** Notification sound when opponent joins hosted multiplayer game - play sound.

**Task:** Add "play sound" to the start of the match on host side.

**Blocks:** Nothing

### UI: Mods indicator for multiplayer

**Prioirity:** Medium

**Description:** Host chooses is mods allowed or not

**Task:** add checkbox to UI and check of squad of player who wants to connect

**Blocks:** Nothing

### UI: Skip all skippable triggers

**Prioirity:** Low

**Description:** If player has few skippable triggers (like 2x Glitterstim and Coutermeasures), he can press Skip button to skip all these triggers and avoid "Yes/No" questions.

**Task:** Add flag to all triggers that can be skipped. Show skip button with correct delegate duting this decision subphase.

**Blocks:** Nothing