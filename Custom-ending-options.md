# TODO

- `Animations` node
- Not all nodes are usable by all actors/some are specific to one actor/ending
- Testing all this

# Create the files in the `ending` folder to provide custom behaviour trees to the ending/actors:

### Main Babe:

- custom_main_ending.xml
- custom_main_king.xml
- custom_main_babe.xml
- custom_main_cherub.xml

### New Babe+:

- custom_nbp_ending.xml
- custom_nbp_king.xml
- custom_nbp_babe.xml
- custom_nbp_hanging_babe.xml
- custom_nbp_cherubs.xml
- custom_nbp_crow.xml

### Ghost of the Babe:

- custom_owl_ending.xml
- custom_owl_king.xml
- custom_owl_babe.xml
- custom_owl_gargoyle.xml
- custom_owl_bird.xml

# Ending XML Behaviour Tree Reference

## BT Nodes

The final node should always be a suicide node

## Composites

### RestartSequencer

```
<RestartSequencer>
    <!-- BT nodes -->
</RestartSequencer>
```

### Selector

```
<Selector>
    <!-- BT nodes -->
</Selector>
```

### SequenceOnce

```
<SequenceOnce>
    <!-- BT nodes -->
</SequenceOnce>
```

### Sequencer

```
<Sequencer>
    <!-- BT nodes -->
</Sequencer>
```

### Simultaneous

```
<Simultaneous>
    <!-- BT nodes -->
</Simultaneous>
```

### RandomSelector

```
<RandomSelector>
    <!-- BT nodes -->
</RandomSelector>
```

### RunAllAnySuccess

```
<RunAllAnySuccess>
    <!-- BT nodes -->
</RunAllAnySuccess>
```

## other

### Evaluator

**Required:**

- `Condition` - one BT node
- `Func` - one BT node

```
<Evaluator>
    <Condition>
        <!-- BT node -->
    </Condition>
    <Func>
        <!-- BT node -->
    </Func>
</Evaluator>
```

### EndingScroll

**Required:**

- `Step`
  - `X` - Float
  - `Y` - Float
- `Repetitions` - Integer

```
<EndingScroll>
    <Step>
        <X>1.0</X>
        <Y>0.0</Y>
    </Step>
    <Repetitions>30</Repetitions>
</EndingScroll>
```

### CoupleAnim

**Required:**

- `WalkOne` - Sprite
- `WalkTwo` - Sprite
- `WalkSmear` - Sprite

**Optional:**

- `Speed` - Integer, defaults to `1`

```
<CoupleAnim>
    <WalkOne>Regular.walk_one</WalkOne>
    <WalkTwo>Regular.walk_two</WalkTwo>
    <WalkSmear>Regular.walk_smear</WalkSmear>
    <Speed>1</Speed>
</CoupleAnim>
```

### PauseNode

**Required:** Float value

```
<PauseNode>1.5</PauseNode>
```

### SetSpriteNode

**Required:** Sprite value

```
<SetSpriteNode>Regular.idle</SetSpriteNode>
```


### GetSpriteNode

Does the same as SetSpriteNode

**Required:** Sprite value

```
<GetSpriteNode>Regular.idle</GetSpriteNode>
```

### SetSpriteEffectNode

**Required:** SpriteEffects value

**Options:**

- `None`
- `FlipHorizontally`
- `FlipVertically`

```
<SetSpriteEffectNode>FlipHorizontally</SetSpriteEffectNode>
```

### ReceiverWaitNode

**Required:** String value

```
<ReceiverWaitNode>ReceiverName</ReceiverWaitNode>
```

### BroadcastNode

**Required:** String value

```
<BroadcastNode>EventName</BroadcastNode>
```

### PlaySFX

**Required:** Sound value

**Options:**

- `Audio.Plink`
- `Audio.PressStart`
- `Audio.NewLocation`
- `Audio.Talking`
- `Audio.RaymanSFX`
- `Audio.WaterSplashEnter`
- `Audio.WaterSplashExit`
- `Babe.Jump`
- `Babe.Kiss`
- `Babe.Mou`
- `Babe.Pickup`
- `Babe.Scream`
- `Babe.Surprised`
- `Menu.CursorMove`
- `Menu.Select`
- `Menu.MenuOpen`
- `Menu.MenuFail`
- `Menu.TitleHit`
- `Music.TitleScreen`
- `Music.Opening`
- `Music.Ending`
- `Music.Ending2`
- `Music.Ending3`
- `Player.Jump`
- `Player.Land`
- `Player.Bump`
- `Player.Splat`
- `Player.IceJump`
- `Player.IceLand`
- `Player.SnowJump`
- `Player.SnowLand`
- `Player.SnowSplat`
- `Player.IronLand`
- `Player.IronSplat`
- `Player.WaterJump`
- `Player.WaterLand`
- `Player.WaterBump`
- `Player.WaterSplat`
- `Player.SandLand`
- `Player.EndingParasol`

```
<PlaySFX>Babe.Jump</PlaySFX>
```

### MoveNode

**Required:**

- `Repetitions` - Integer
- `DeltaMove`
  - `X` - Float
  - `Y` - Float

```
<MoveNode>
    <Repetitions>30</Repetitions>
    <DeltaMove>
        <X>1.0</X>
        <Y>0.0</Y>
    </DeltaMove>
</MoveNode>
```

### CheckBBKey

**Required:**

- `Key` - String
- `Value` - Integer

```
<CheckBBKey>
    <Key>MyKey</Key>
    <Value>1</Value>
</CheckBBKey>
```

### SetBBKeyNode

**Required:**

- `Key` - String
- `Value` - Integer

```
<SetBBKeyNode>
    <Key>MyKey</Key>
    <Value>1</Value>
</SetBBKeyNode>
```

### CherubsDeliver

Only MB and NB+

```
<CherubsDeliver />
```

### CherubsEscape

Only MB and NB+

```
<CherubsEscape />
```

### GiveWearableItemNode

**Required:** Items value

**Options:**

- `Crown`
- `Shoes`
- `CrownNBP`
- `SnakeRing`
- `GiantBoots`
- `Cap`
- `GnomeHat`
- `Tunic`
- `YellowShoes`
- `CrownOwl`
- `CapeOwl`

Non-wearable/invalid items

- `GoldRing`
- `Ruby`
- `Silver`
- `BabeGhostItem`
- `GhostFragment`
- `Shroom`
- `BugNote`

```
<GiveWearableItemNode>Crown</GiveWearableItemNode>
```

### StaticNode

**Required:**

- `Result` - BTresult
- One BT node

**Result options:**

- `Running`
- `Success`
- `Failure`

```
<StaticNode>
    <Result>Success</Result>
    <Jump />
</StaticNode>
```

### `LoopingAnimNode`

**Required:**

- `Step` - Float
- `Sprites`
- One or more `Sprite` elements - Sprite value

```
<LoopingAnimNode>
    <Step>0.1</Step>
    <Sprites>
        <Sprite>NBPBabe.BabeGroundIdle_0</Sprite>
        <Sprite>NBPBabe.BabeGroundIdle_1</Sprite>
        <Sprite>NBPBabe.BabeGroundIdle_2</Sprite>
    </Sprites>
</LoopingAnimNode>
```

**Sprite options:** See Sprite Values.

### PlayMusic

```
<PlayMusic />
```

### EndNode

```
<EndNode />
```

### SuicideNode

```
<SuicideNode />
```

## Main Babe specific

They might still be usable in other endings but are otherwise set in what they do

### JumpUp

From king

```
<JumpUp />
```

### FallDown

From king

```
<FallDown />
```

### JumpToTargetHeight

From king

**Required:**

- `Velocity` - Float
- `TargetMove` - Float

```
<JumpToTargetHeight>
    <Velocity>10.0</Velocity>
    <TargetMove>100.0</TargetMove>
</JumpToTargetHeight>
```

### JumpInPlace

From king  
JumpToTargetHeight with speed already set

**Required:**

- `Speed` - Integer

```
<JumpInPlace>
    <Speed>10</Speed>
</JumpInPlace>
```

### Jump

From babe

```
<Jump />
```

### IdleAnim

From babe

```
<IdleAnim />
```

### PutOnCrown

```
<PutOnCrown />
```

### CherubsDeliverAnim

```
<CherubsDeliverAnim />
```

### CherubsEscapeAnim

```
<CherubsEscapeAnim />
```

## New Babe+ specific

### BabeJump

```
<BabeJump />
```

### GiveCrownNBP

```
<GiveCrownNBP />
```

## Ghost of the Babe specific

### IsBirdDone

```
<IsBirdDone />
```

### PlayEventSFX

EventSFX names are strings, so I can't really provide a full list, the GotB lightning is "lightning".

**Required:** String value

```
<PlayEventSFX>EventName</PlayEventSFX>
```

### SpawnLightning

```
<SpawnLightning />
```

---

# Sprite Values

Sprite values use the format:

`Category.SpriteKey`

## Regular

- `Regular.idle`
- `Regular.walk_one`
- `Regular.walk_smear`
- `Regular.walk_two`
- `Regular.jump_charge`
- `Regular.jump_up`
- `Regular.jump_fall`
- `Regular.jump_bounce`
- `Regular.splat`
- `Regular.stretch_one`
- `Regular.stretch_smear`
- `Regular.stretch_two`
- `Regular.look_up`

## Babe

- `Babe.BabeIdle_0`
- `Babe.BabeIdle_1`
- `Babe.BabeIdle_2`
- `Babe.BabeJump_0`
- `Babe.BabeJump_1`
- `Babe.BabeJump_2`
- `Babe.BabeJump_3`
- `Babe.BabeKiss`

## BabeCouple

- `BabeCouple.IdleLeft`
- `BabeCouple.IdleRight`
- `BabeCouple.Charge`
- `BabeCouple.WalkLeft_0`
- `BabeCouple.WalkLeft_1`
- `BabeCouple.WalkLeft_2`
- `BabeCouple.WalkRight_0`
- `BabeCouple.WalkRight_1`
- `BabeCouple.WalkRight_2`
- `BabeCouple.JumpDunk`
- `BabeCouple.JumpParasol`
- `BabeCouple.Flying_0`
- `BabeCouple.Flying_1`
- `BabeCouple.Flying_2`
- `BabeCouple.FlyingUpskirt_0`
- `BabeCouple.FlyingUpskirt_1`
- `BabeCouple.FlyingUpskirt_2`

## Ending1Misc

- `Ending1Misc.KingSnatch_0`
- `Ending1Misc.KingSnatch_1`
- `Ending1Misc.CherubsDeliver_0`
- `Ending1Misc.CherubsDeliver_1`
- `Ending1Misc.CherubsEscape_0`
- `Ending1Misc.CherubsEscape_1`

## NBPKing

- `NBPKing.LookUpGrab_0`
- `NBPKing.LookUpGrab_1`
- `NBPKing.CoupleIdleLeft`
- `NBPKing.CoupleIdleRight`
- `NBPKing.CoupleWalkOne`
- `NBPKing.CoupleWalkSmear`
- `NBPKing.CoupleWalkTwo`
- `NBPKing.CoupleCharge`
- `NBPKing.CouplePantyLook_0`
- `NBPKing.CouplePantyLook_1`
- `NBPKing.CoupleJump_0`
- `NBPKing.CoupleJump_1`
- `NBPKing.CoupleJump_2`
- `NBPKing.CoupleFlying_idle`
- `NBPKing.CoupleFlyingFlap_0`
- `NBPKing.CoupleFlyingFlap_1`
- `NBPKing.CoupleFlyingFlap_2`
- `NBPKing.BirdDive`
- `NBPKing.CherubDeliver_0`
- `NBPKing.CherubDeliver_1`
- `NBPKing.CherubEscape_0`
- `NBPKing.CherubEscape_1`
- `NBPKing.LookDown`

## NBPBabe

- `NBPBabe.BabeGroundIdle_0`
- `NBPBabe.BabeGroundIdle_1`
- `NBPBabe.BabeGroundIdle_2`
- `NBPBabe.BabeFloatIdleCrown_0`
- `NBPBabe.BabeFloatIdleCrown_1`
- `NBPBabe.BabeFloatIdleCrown_2`
- `NBPBabe.BabeFloatIdle_0`
- `NBPBabe.BabeFloatIdle_1`
- `NBPBabe.BabeFloatIdle_2`
- `NBPBabe.BabeFloatIdleImpressed_0`
- `NBPBabe.BabeFloatIdleImpressed_1`
- `NBPBabe.BabeFloatIdleImpressed_2`
- `NBPBabe.BabeFloatIdleArm_0`
- `NBPBabe.BabeFloatIdleArm_1`
- `NBPBabe.BabeFloatIdleArm_2`
- `NBPBabe.BabeFloatIdleArm2_0`
- `NBPBabe.BabeFloatIdleArm2_1`
- `NBPBabe.BabeFloatIdleArm2_2`
- `NBPBabe.BabeJump_0`
- `NBPBabe.BabeJump_1`
- `NBPBabe.BabeJump_2`
- `NBPBabe.BabeKiss`
- `NBPBabe.BabeLaugh_0`
- `NBPBabe.BabeLaugh_1`
- `NBPBabe.BabeGiveCrown_0`
- `NBPBabe.BabeGiveCrown_1`
- `NBPBabe.BabeGiveCrown_2`
- `NBPBabe.BabeBirdGrabbed_0`
- `NBPBabe.BabeBirdGrabbed_1`
- `NBPBabe.BabeBirdGrabbed_2`

## OWLKing

- `OWLKing.SpiritBomb`
- `OWLKing.Hands`
- `OWLKing.GrabSmear`
- `OWLKing.CoupleIdle`
- `OWLKing.CoupleWalkOne`
- `OWLKing.CoupleWalkSmear`
- `OWLKing.CoupleWalkTwo`
- `OWLKing.CoupleCharge`
- `OWLKing.CoupleJump`
- `OWLKing.CoupleSquash`
- `OWLKing.FlyingHolding_0`
- `OWLKing.FlyingHolding_1`
- `OWLKing.FlyingReposition_0`
- `OWLKing.FlyingReposition_1`
- `OWLKing.FlyingSitting_0`
- `OWLKing.FlyingSitting_1`
- `OWLKing.FlyingSittingBabeLook_0`
- `OWLKing.FlyingSittingBabeLook_1`
- `OWLKing.FlyingSittingCoupleLook_0`
- `OWLKing.FlyingSittingCoupleLook_1`
- `OWLKing.FlyingSittingBabeBlush_0`
- `OWLKing.FlyingSittingBabeBlush_1`

## OWLBabe

- `OWLBabe.Step_0`
- `OWLBabe.Step_1`
- `OWLBabe.Notice`
- `OWLBabe.Panic_0`
- `OWLBabe.Panic_1`
- `OWLBabe.InLove`
- `OWLBabe.Anticipating_0`
- `OWLBabe.Anticipating_1`

## OWLGargoyle

- `OWLGargoyle.StepOnMe`
- `OWLGargoyle.Notice`
- `OWLGargoyle.Panic_0`
- `OWLGargoyle.Panic_1`
- `OWLGargoyle.Run_0`
- `OWLGargoyle.Run_1`
- `OWLGargoyle.Hide`

## OWLBird

- `OWLBird.GivingCrown_0`
- `OWLBird.GivingCrown_1`
- `OWLBird.GivingCrown_2`

# Main babe, actor babe example, but I added lightning everywhere

File: `custom_main_babe.xml`

```
<Simultaneous>
    <Selector>
        <Evaluator>
            <Condition>
                <CheckBBKey>
                    <Key>BB_DO_IDLE_KEY</Key>
                    <Value>0</Value>
                </CheckBBKey>
            </Condition>
            <Func>
                <IdleAnim/>
            </Func>
        </Evaluator>
    </Selector>
    <Sequencer>
        <SetBBKeyNode>
            <Key>BB_DO_IDLE_KEY</Key>
            <Value>0</Value>
        </SetBBKeyNode>
        <ReceiverWaitNode>scroll over 123</ReceiverWaitNode>
        <PauseNode>1.0</PauseNode>
        <SpawnLightning/>
        <SetBBKeyNode>
            <Key>BB_DO_IDLE_KEY</Key>
            <Value>1</Value>
        </SetBBKeyNode>
        <SetSpriteNode>Babe.BabeJump_0</SetSpriteNode>
        <PauseNode>0.5</PauseNode>
        <SpawnLightning/>
        <PlaySFX>Menu.Select</PlaySFX>
        <Jump/>
        <SetSpriteNode>Babe.BabeJump_3</SetSpriteNode>
        <PlaySFX>Menu.TitleHit</PlaySFX>
        <PauseNode>0.1</PauseNode>
        <SetBBKeyNode>
            <Key>BB_DO_IDLE_KEY</Key>
            <Value>0</Value>
        </SetBBKeyNode>
        <PauseNode>0.5</PauseNode>
        <SpawnLightning/>
        <MoveNode>
            <Repetitions>44</Repetitions>
            <DeltaMove>
                <X>-1</X>
                <Y>0</Y>
            </DeltaMove>
        </MoveNode>
        <PauseNode>0.4</PauseNode>
        <SpawnLightning/>
        <SetBBKeyNode>
            <Key>BB_DO_IDLE_KEY</Key>
            <Value>1</Value>
        </SetBBKeyNode>
        <SetSpriteNode>Babe.BabeKiss</SetSpriteNode>
        <PlaySFX>Babe.Kiss</PlaySFX>
        <PauseNode>0.5</PauseNode>
        <SpawnLightning/>
        <SetBBKeyNode>
            <Key>BB_DO_IDLE_KEY</Key>
            <Value>0</Value>
        </SetBBKeyNode>
        <BroadcastNode>cherub play</BroadcastNode>
        <PauseNode>1.0</PauseNode>
        <SpawnLightning/>
        <MoveNode>
            <Repetitions>8</Repetitions>
            <DeltaMove>
                <X>1</X>
                <Y>0</Y>
            </DeltaMove>
        </MoveNode>
        <ReceiverWaitNode>KILL</ReceiverWaitNode>
        <PlaySFX>Babe.Pickup</PlaySFX>
        <SuicideNode/>
    </Sequencer>
</Simultaneous>
```