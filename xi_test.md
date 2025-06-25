# Introduction
## Universal truths
- Tests run one at a time, top to bottom when reading a file.
- Simulation worlds are scoped to a file, and can optionally be scoped to each test. See [setup/teardown] section.
- Each test is sandboxed and does not impact other tests.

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

## Setup / Teardown
It is possible to define setup / teardown steps in a test suite.

Setup and teardown either run once, or for every test case depending on how they have been defined.

### Run once for current suite
Use ``setup()`` to prepare an environment where each test case either does not strictly care about sharing state, or when designing test cases that build on the previous cases. Assertions can be performed in the block.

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

```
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

```
describe('THF', function()
    local client, player

    -- Create a THF75 player once.
    setup(function()
        client, player = xi.test.world:spawnPlayer({ zone = xi.zone.KUFTAL_TUNNEL })

        player:changeJob(xi.job.THF)
        player:setLevel(75)
    end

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

