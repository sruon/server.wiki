# Introduction

## Terminology
Some terms are used interchangeably but generally:
- world: Understood to be the "FFXI World" but this can also refer to what LSB knows as the MapServer.
- test suites: a collection of test cases, often (always?) equals to all the tests found in a given file
- test cases: one set of steps and assertions that is part of a suite
- client: The client in this context refers to the objects emulating the FFXI client. As if you had performed actions from an actual FFXI client.
- player: Player refers to the actual FFXI character that is being used for testing. It can either refer to the CCharEntity or the wrapped CLuaBaseEntity

## Universal truths
- Tests run one at a time, top to bottom when reading a file.
- Simulation worlds are scoped to a file, and can optionally be scoped to each test. See [setup/teardown] section.
- Each test is sandboxed and does not impact other tests.
- Each test get a different PRNG seed

## Limitations
- Multi-process tests are not yet supported. It is not possible to spawn players in a way that emulates them being on different `xi_map` processes.
  - This effectively means systems relying on ZMQ communication for their processing cannot be reliably tested at this time.

# Getting Started

## Directory structure

Tests must be located in ``scripts/tests/suites``, if possible nested in the appropriate folders pertaining to their kind.

Create subfolders as needed so that individual test files remain relatively short.

Examples:
- scripts/tests/suites/missions/cop.lua
- scripts/tests/suites/jobs/brd.lua
- scripts/tests/suites/systems/magic/immunobreak.lua
- scripts/tests/suites/systems/magic/magicburst.lua

## Test structure

A test suite must contain an arbitrary number of nested `describe` blocks, and at least one `it` block.

```lua
-- Minimally viable test
describe('True', function()
  it('is true', function()
    assert.is_true(true)
  end)
end)
```

describe blocks can be nested to provide a human-readable delineation between different tests, or to support different setup/teardowns for each blocks.

## Test names

Test names are a concatenation of each describe block. Care should be taken to ensure the resulting fully qualified name is an intelligible English sentence that conveys the right amount of context.

```lua
describe('Magic burst', function()
  it('should increase damage', function() -- -> Magic burst should increase damage
    -- Actual code to cast a magic burst and assert
  end)
end)
```

It is also acceptable to describe tests using the naming convention of the system under test
```lua
describe('CBaseEntity', function()
  describe('getItems', function()
    it('should find owned items', function()       -- CBaseEntity getItems should find owned items
      -- Test code goes here
    end)

    it('should not find unowned items', function() -- CBaseEntity getItems should not find unowned items
      -- Test code goes here
    end)
  end)
end)
```

### Tagging tests
You may optionally specify one or more tags in the test name. These can be used to selectively include or exclude tests when running xi_test.

```lua
describe('Tagged tests', function()
  describe('', function()
    it('is very #long #ci', function()
    end)

    it('magic related #magic', function()
    end)
  end)
end)
```

By default, both tests would be run but by passing special arguments to xi_test they could be filtered for inclusion/exclusive.

```shell
# Will run every tests except those tagged with #long
xi_test --exclude long

# Will run only tests tagged with #magic
xi_test --include magic
```

Arguments can be mixed in different ways, described in the "Arguments" section of this document.

## Designing a good test
Before writing any code, think about _what_ you are attempting to test and how you will go about it. 

The framework is flexible enough to allow testing in various ways:
1. By simulating a FFXI client emitting packets to the server
2. By making use of existing Lua bindings and performing assertions

As an example if you wanted to test the magic system, you could either test against the Lua-based functions (using #2) or emulate a client casting Stone. 

Generally, testing using client emulation is going to be the preferred way but intricate systems will benefit from also testing directly the inner functions.

Reusing the magic system example, given the amount of calculations and parameters that go into calculating the final value, it would be saner to test directly each function than to rely on a simulated Stone cast.

Keep in mind that a few good tests are better than a lot of noisy tests.

# Testing guide
## Setup / Teardown
It is possible to define setup / teardown steps in a test suite.

Setup and teardown either run once, or for every test case depending on how they have been defined.

### Run once for current suite
Use `setup()` to prepare an environment where each test case either does not strictly care about sharing state, or when designing test cases that build on the previous cases. Assertions can be performed in the block.

Examples:
- Testing a mob properties, where the mob entity is not mutated during the test
- Testing several successive steps for a Quest

```lua
-- Retrieve Fafnir once and check some stats
describe('Fafnir', function()
  local fafnir

  setup(function()
    -- Only retrieve Fafnir once
    fafnir = GetNPCByID(zones[xi.zone.DRAGONS_AERY].mob.FAFNIR_QM)
    assert.is_not_nil(fafnir)
    fafnir:spawn()
  end)

  it('is spawned', function()
    assert.is_true(fafnir:isSpawned())
  end)

  it('has a lot of HP', function()
    assert.is_true(fafnir:getHP() > 10000)
  end)
end)
```

### Run before every case
Use to prepare a clean isolated environment. This is the ****preferred way**** to ensure complete isolation between test cases.

Note that when building tests in this way, any step executed in a previous case may need to be repeated to get to the correct testable state.

```lua
describe('Treasure Hunter', function()
    local client, player

    before_each(function()
        client, player = xi.test.world:spawnPlayer({ zone = xi.zone.KUFTAL_TUNNEL })

        player:changeJob(xi.job.THF)
        player:setLevel(75)
    end)

    it('equals TH2 for a naked THF75', function()
        assert.player(player).has.modifier(xi.mod.TREASURE_HUNTER, 2)
    end)

    it('equals TH3 with Thiefs Knife', function()
        player:addItem(xi.item.THIEFS_KNIFE)
        player:equipItem(xi.item.THIEFS_KNIFE, nil, xi.slot.MAIN)
        assert.player(player).has.modifier(xi.mod.TREASURE_HUNTER, 3)
    end)

    it('equals TH4 with Thiefs Knife and Assassins Armlets', function()
        -- You have to give a Thief's Knife again, since player is now a brand new naked THF75
        player:addItem(xi.item.THIEFS_KNIFE)
        player:equipItem(xi.item.THIEFS_KNIFE, nil, xi.slot.MAIN)
        player:addItem(xi.item.ASSASSINS_ARMLETS)
        player:equipItem(xi.item.ASSASSINS_ARMLETS)
        assert.player(player).has.modifier(xi.mod.TREASURE_HUNTER, 4)
    end)
end)
```

### Mixing both types
It is possible to mix both ``setup`` and ``before_each`` blocks

```lua
describe('THF', function()
    local client, player

    -- Create a THF75 player once.
    setup(function()
        client, player = xi.test.world:spawnPlayer({ zone = xi.zone.KUFTAL_TUNNEL })

        player:changeJob(xi.job.THF)
        player:setLevel(75)
    end)

    -- But clear the inventory and reequip a Thief's Knife before every case
    before_each(function()
        player:delContainerItems(xi.inv.INVENTORY)
        player:addItem(xi.item.THIEFS_KNIFE)
        player:equipItem(xi.item.THIEFS_KNIFE, nil, xi.slot.MAIN)
    end)

    it('can make lots of gils', function()
        -- Kill mobs, track drops, idk
    end)
end)
```

### Teardown / after_each
Similar concepts can be applied in reverse for cleaning up after a test.

- `after_each` will execute after every case
- `teardown` will execute at the end of the current `define block.

## Manipulating the world state
The SimulationWorld class exposes various controls to modify the world state. It is available through the global `xi.test.world`

### spawnPlayer({ zone? })
Creates a new player character in the optionally given zone (default GM Home) and returns a client along with the player

```lua
describe('xi_test', function()
    local client, player

    setup(function()
        client, player = xi.test.world:spawnPlayer()
        -- Client is used to simulate FFXI client interactions
        -- Player is the actual CLuaBaseEntity
        player:setJob(xi.job.THF)
    end)
end)
```

### tick(count?) / tickEntity(CBaseEntity)
Moves the world forward a certain amount of ticks (default 1). If using actions that only update world state on ticks, you will need to use it explicitely.

`tick` will tick ALL entities, use `tickEventity(entity)` to tick only a given entity

Note that ticking on its own does not meaningfully move the clock forward, see the next section for that.

```lua
describe('xi_test', function()
    local client, player

    setup(function()
        client, player = xi.test.world:spawnPlayer()
    end)

    it('execute ticks', function()
        xi.test.world:tick()             -- tick once
        xi.test.world:tick(10)           -- tick 10 times
        xi.test.world:tickEntity(player) -- Only tick the player
    end)
end)
```

### loadZone(zone)
Explicitely ask the map server to load a given zone. In most cases it is not necessary as it is handled behind the scene when the player is moved across zones. 

However during certain events teleporting the player to a different zone, the zone must be pre-loaded.

```lua
describe('xi_test', function()
    local client, player

    setup(function()
        client, player = xi.test.world:spawnPlayer()
    end)

    it('teleports player to Hall of the Gods', function()
        -- Upcoming CS will dump us in Hall of the Gods.
        -- TODO: Figure out how we can smartly load it on demand.
        xi.test.world:loadZone(xi.zone.HALL_OF_THE_GODS)

        client:enterBcnmViaNpc("_513", xi.battlefield.id.CELESTIAL_NEXUS)
        client:expectBcnmWin()

        -- After the final cutscene, you appear in Hall of the Gods.
        assert.equal(player:getZoneID(), xi.zone.HALL_OF_THE_GODS)
    end)
end)
```

### skipTime(seconds/table)
Moves the server clock forward by the given amount. Either passed as seconds or as a table containing seconds/minutes/hours/days.

Skipping time executes expired tasks automatically.

```lua
describe('xi_test', function()
    local client, player

    setup(function()
        client, player = xi.test.world:spawnPlayer()
    end)

    it('can reuse items', function()
        -- Some arbitrary charged item
        local item = player:getItem(xxx)
        client:useItem(player, item)
        xi.test.world:tick()
        -- Do some assertions here

        -- Skip time forward by 30 seconds and try again
        xi.test.world:skipTime(30)
        client:useItem(player, item)
        xi.test.world:tick()
        -- Do some more assertions here
    end)
end)
```

### setSeed(seed) / seed()
Sets the PRNG seed to a provided value, allowing deterministic random values for testing.

The seed is forcibly reset between tests.

```lua
xi.test.world:setSeed(1)
math.random(1000)    -- First random will return 134

xi.test.world:seed() -- PRNG gets a new seed
math.random(1000)    -- Who knows!
```

### setRegionOwner(region, nation)
Sets the region to be controlled by the given nation.

```lua
-- TODO: This should be on world directly
xi.test.world.simulation:setRegionControl(xi.region.XXX, xi.nation.WINDURST)
```

## Simulating client interactions
The SimulationClient class exposes controls to emulate actual client interactions. This works by injecting crafted packets into their dedicated handlers.
Note that this skips all sort of session validation (MapServer::recv_parse) and may have odd behavior due to that fact.

### gotoZone(zone)

Ensures the server loads the zone, updates the session state for zoning and sends a 0x0A packet. Player will be immediately put into any valid onZoneIn event/cutscene.

```lua
client:gotoZone(xi.zone.RABAO)
```

### sendPacket(packet)
Sends an arbitrary crafted packet. Use PacketBuilder to make a new packet.

```lua
-- Create a new action packet that triggers a NPC
local packet = PacketBuilder:new(0x1A)
packet:setU16(0x08, target:getTargID())
packet:setU8(0x0A, 0x00) -- Trigger

client:sendPacket(packet)
```

### useSpell / useWeaponskill / useAbility / changeTarget / rangedAttack
Sends crafted action packets.
```lua
client:useSpell(target, xi.spell.DIA)
```

### useItem(target, itemSlotId, itemStorageId)
Sends a crafted item usage packet
```lua
client:useItem(player, itemSlot, xi.inv.INVENTORY)
```

### tradeNpc(npcName/ID, itemsTable, expectedEvent?)
Teleports to the given NPC, trades the items and optionally waits for an event to be executed.
```lua
client:tradeNpc('Esca', { xi.item.EAGLE_BUTTON }, { eventId = 121 })
```

### expectEvent() / eventFinish() / eventUpdate()
Expect given event, then emits the appropriate packets responses.

### inviteParty() / formAlliance() / acceptPartyInvite()
Emits crafted packets to form parties.

## Assertions
Beyond the built-in Lua assert, [luassert exposes various helpers](https://lunarmodules.github.io/busted/#asserts) for easy human readable assertions

Expected values come first, followed by the value being asserted.
```lua
describe('xi_test', function()
    local client, player

    setup(function()
        client, player = xi.test.world:spawnPlayer()
    end)

    it('asserts all the things', function()
        assert.is_true(true)
        assert.is.not_true("Yes")
        assert.is.truthy("Yes")
        assert.is_false(false)
        assert.is.not_false(nil)
        assert.is.falsy(nil)
        assert.are.same(expected, obj)
    end)
end)
```

Certain LSB specific assertions are built-in and detailed in the `scripts/tests/assertions` folder
```lua
describe('xi_test', function()
    local client, player

    setup(function()
        client, player = xi.test.world:spawnPlayer()
    end)

    it('asserts all the things', function()
        -- Certain assertions exist on the player directly
        assert.player(player).has.item(xi.item.XXX)
        assert.player(player).has.ki(xi.ki.XXX)
        assert.player(player).has.modifier(xi.mod.XXX)

        -- Some are nested below intermediary objects
        assert.player(player).quest(xi.questLog.XXX, xi.quest.id.XXX)
            .has.status(xi.questStatus.QUEST_ACCEPTED)
    end)
end)
```

```shell
scripts/tests/suites\systems\quest_interaction.lua:27: Expected quest to have status (string) 'QUEST_COMPLETED (2)', but found (string) 'QUEST_ACCEPTED (1)'.


stack traceback:
	scripts/tests/suites\systems\quest_interaction.lua:27: in function <scripts/tests/suites\systems\quest_interaction.lua:22>

[  FAILED  ] scripts/tests/suites\systems\quest_interaction.lua:22: [IF] Quest: The Pickpocket should accept the quest (0.00 ms)
```

## Observing functions parameters, results

[Spies](https://lunarmodules.github.io/busted/#spies-mocks-stubs) allow the observation of specified functions, in order to assert if they were called during a test case, with the expected arguments and that they returned the expected values.

```lua
-- Boilerplate left out
describe('xi.spells.damage.calculateDayAndWeather', function()
  local player, client = ...
  local mob = ...

  it('increases damage with matching weather', function()
    -- Create a new spy and temporarily replace the global
    -- The global is automatically reverted when the case ends
    xi.spells.damage.calculateDayAndWeather = spy.new(xi.spells.damage.calculateDayAndWeather)
    player:setMod(xi.mod.FORCE_EARTH_DWBONUS, 1)
    player:setWeather(xi.weather.SAND_STORM)
    
    -- This sends a packet.
    client:useSpell(mob, xi.magic.spell.STONE)

    
    -- Assert that the function was called. Optional parameter specify count.
    assert.spy(xi.spells.damage.calculateDayAndWeather).was.called()
    
    -- Assert that the function returned 1.25
    assert.spy(xi.spells.damage.calculateDayAndWeather).returned_with(1.25)

    -- Parameters can also be asserted
    assert.spy(xi.spells.damage.calculateDayAndWeather).was.called_with(xxx, xi.magic.spell.STONE, false)
  end)
end)
```

## Replacing a global function (mock/patch)
Given the nature of the `xi` god object, simply replacing the appropriate table entry with a new function will allow the execution of your code, to say, force a specific result to be returned. The original function must be replaced when done executing your test case, else it risks leaking to other tests.

An helper is provided to perform a function replacement during the execution of your test case

```lua
local utils = require('scripts/tests/utils')

-- Boilerplate left out
local fakeEffectGain = function(target, effect)
  target:addMod(xi.mod.DEF, 666)
end

describe('xi.effects.protect', function()
    it('can be mocked to grant 666 DEF', function()
        local existingDef = player:getStat(xi.mod.DEF)

        -- table where the function is located, name of the key in table, replacement func, test code
        utils.mock(xi.effects.protect, 'onEffectGain', fakeEffectGain, function(mockedFn)
            -- This sends an actual spellcast packet
            client:useSpell(player, xi.magic.spell.PROTECT)

            -- Wait for the spell to finish casting
            xi.test.world:skipTime(3)

            assert.is.equal(existingDef + 666, player:getStat(xi.mod.DEF))

            -- mockedFn is a luassert.assert.spy
            mockedFn.was.called()
        end)

        -- Anything after this block will use the original function
    end)
end)

```