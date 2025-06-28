# Introduction

`xi_test` embeds the equivalent of a fully functional `xi_map` server and executes various tests defined in the `scripts/tests` folder. 

Helpers are available to simulate client interactions as if they had come from an actual FFXI client.

## Universal truths
- Tests run one at a time, top to bottom when reading a file.
- Simulation worlds are scoped to a file, and can optionally be scoped to each test.
- Each test get a different PRNG seed

## Limitations
- Multi-process tests are not yet supported. It is not possible to spawn players in a way that emulates them being on different `xi_map` processes.
- World messages are not yet processed

# Getting Started
## Building xi_test
Follow the [Quick Start Guide](https://github.com/LandSandBoat/server/wiki/Quick-Start-Guide) to prepare all dependencies and build the binaries.

`xi_test` expects the same requirements as a fully functioning `xi_map`, namely a working database with tables imported. You will also need a working `luajit` executable in your path to build.

### LuaJIT on Windows
In a Powershell terminal, use the following command:

```
winget install --id=DEVCOM.LuaJIT  -e
```

Note that you may need to restart your session and/or computer for your environment `Path` variable to include the newly installed `luajit.exe`

### LuaJIT on Debian/Ubuntu
In a shell, use the following command:

```
sudo apt install luajit
```

### LuaJIT on MacOS
If you use [homebrew](https://formulae.brew.sh/formula/luajit):

```
brew install luajit
```

## Executing xi_test
### VSCode
Several new launch targets should now show under your `Launch Configurations`

![image](https://github.com/user-attachments/assets/05d5b2ab-27a0-4c3a-adf8-b1b5679ca445)

### Visual Studio
A new `xi_test` target should appear under `Run/Debug configurations`

![image](https://github.com/user-attachments/assets/2f4eeb09-4047-4500-b688-38bd78c3653c)

Note that this target has no argument by default and will fail on the first failing test and not continue.

### Other
In a terminal/shell/your IDE debug configuration, target the xi_test binary.

```
# Add arguments as needed
./xi_test
```

## Arguments
### --keep-going (default false)
`xi_test` fails fast by default. Using this flag lets all test proceed regardless of failures.

```shell
./xi_test --keep-going
```

### --runs (default 1)
Specify the number of repeat that should occur.

```shell
./xi_test --runs 5
```

### --verbose (default false)
Prints more detailed stack traces on failures.

```shell
./xi_test --verbose
```

### --tags (can be repeated) (default empty)
Filter tests so only those with #tag are executed.

```shell
./xi_test --tags magic --tags ci --tags long
# Will execute tests with either #magic #ci or #long tag
```

### --exclude-tags (can be repeated) (default empty)
Opposite of --tags

```shell
./xi_test --exclude-tags long
# Will execute all tests except those tagged with #long
```

### --filter (can be repeated) (default empty)
Filter tests so only those containing the filtered string will be executed

```shell
./xi_test --filter BST
# Will execute any test whose name contains BST
```

### --filter-out (can be repeated) (default empty)
Opposite of --filter

```shell
./xi_test --filter-out SMN
# Will execute all tests except those containing SMN
```

### --root (default scripts/tests)
Sets the root of test scripts.

```shell
./xi_test --root myamazingtests/
# Will execute all tests founds in this folder
```

### --name (default empty)
Execute tests matching EXACTLY this name.
```shell
./xi_test --name 'BRD can use Pianissimo'
# Will execute only the test whose name is 'BRD can use Pianissimo'
```

### --output (default term)
Selects an output format. Valid choices are 'term' (gtest style output on terminal) or junit (for CI processing). Note that `junit` output file cannot be specified at this time and defaults to `xi_test.xml`

```shell
./xi_test --output junit
```

## Output formats
### term (gtest)
`--output term` (default behavior) will produce a colorized `gtest` style output

```shell
[==========] Running tests from scanned files.
[----------] Global test environment setup.

[----------] Running tests from scripts/tests/suites\systems\magic\weather.lua
[ RUN      ] scripts/tests/suites\systems\magic\weather.lua:29: xi.spells damage calculateDayAndWeather does not increase damage without matching weather
[       OK ] scripts/tests/suites\systems\magic\weather.lua:29: xi.spells damage calculateDayAndWeather does not increase damage without matching weather (0.00 ms)
[----------] 1 test from scripts/tests/suites\systems\magic\weather.lua (750.00 ms total)

[----------] Global test environment teardown.
[==========] 1 test from 20 test files ran. (781.00 ms total)
[  PASSED  ] 1 test.
```

Note that `xi_map` logs are only printed on test failures.

```shell
[==========] Running tests from scanned files.
[----------] Global test environment setup.

[----------] Running tests from scripts/tests/suites\missions\rotz.lua
[ RUN      ] scripts/tests/suites\missions\rotz.lua:16: Zilart Missions ZM1 to ZM3 should complete ZM1 - The New Frontier
[       OK ] scripts/tests/suites\missions\rotz.lua:16: Zilart Missions ZM1 to ZM3 should complete ZM1 - The New Frontier (125.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:27: Zilart Missions ZM1 to ZM3 should complete ZM2 - Welcome T'Norg
[       OK ] scripts/tests/suites\missions\rotz.lua:27: Zilart Missions ZM1 to ZM3 should complete ZM2 - Welcome T'Norg (16.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:36: Zilart Missions ZM1 to ZM3 should complete ZM3 - Kazham's Chieftainess
[       OK ] scripts/tests/suites\missions\rotz.lua:36: Zilart Missions ZM1 to ZM3 should complete ZM3 - Kazham's Chieftainess (125.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:49: Zilart Missions ZM4 - The Temple of Uggalepih should complete the Sacrificial Chamber battle
[       OK ] scripts/tests/suites\missions\rotz.lua:49: Zilart Missions ZM4 - The Temple of Uggalepih should complete the Sacrificial Chamber battle (219.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:73: Zilart Missions ZM5 - Headstone Pilgrimage should collect Water fragment
[       OK ] scripts/tests/suites\missions\rotz.lua:73: Zilart Missions ZM5 - Headstone Pilgrimage should collect Water fragment (375.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:81: Zilart Missions ZM5 - Headstone Pilgrimage should collect Ice fragment
[       OK ] scripts/tests/suites\missions\rotz.lua:81: Zilart Missions ZM5 - Headstone Pilgrimage should collect Ice fragment (266.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:89: Zilart Missions ZM5 - Headstone Pilgrimage should collect Earth fragment
[       OK ] scripts/tests/suites\missions\rotz.lua:89: Zilart Missions ZM5 - Headstone Pilgrimage should collect Earth fragment (516.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:97: Zilart Missions ZM5 - Headstone Pilgrimage should collect Fire fragment by defeating Tipha and Carthi
[       OK ] scripts/tests/suites\missions\rotz.lua:97: Zilart Missions ZM5 - Headstone Pilgrimage should collect Fire fragment by defeating Tipha and Carthi (640.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:122: Zilart Missions ZM5 - Headstone Pilgrimage should collect Wind fragment by defeating Axesarion
[       OK ] scripts/tests/suites\missions\rotz.lua:122: Zilart Missions ZM5 - Headstone Pilgrimage should collect Wind fragment by defeating Axesarion (766.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:142: Zilart Missions ZM5 - Headstone Pilgrimage should collect Lightning fragment by defeating Legendary and Ancient Weapons
[       OK ] scripts/tests/suites\missions\rotz.lua:142: Zilart Missions ZM5 - Headstone Pilgrimage should collect Lightning fragment by defeating Legendary and Ancient Weapons (687.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:167: Zilart Missions ZM5 - Headstone Pilgrimage should collect Light fragment by defeating Doomed Pilgrims
[       OK ] scripts/tests/suites\missions\rotz.lua:167: Zilart Missions ZM5 - Headstone Pilgrimage should collect Light fragment by defeating Doomed Pilgrims (969.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:187: Zilart Missions ZM5 - Headstone Pilgrimage should complete the mission after collecting all fragments
[       OK ] scripts/tests/suites\missions\rotz.lua:187: Zilart Missions ZM5 - Headstone Pilgrimage should complete the mission after collecting all fragments (0.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:193: Zilart Missions ZM6 and ZM7 - Chamber of Oracles should complete Through the Quicksand Caves and The Chamber of Oracles
[       OK ] scripts/tests/suites\missions\rotz.lua:193: Zilart Missions ZM6 and ZM7 - Chamber of Oracles should complete Through the Quicksand Caves and The Chamber of Oracles (906.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:243: Zilart Missions ZM8 - Return to Delkfutt's Tower should defeat Archduke Kam'lanaut
.\scripts/tests/simulation_client.lua:152: Not currently in an event, expected: 32000

stack traceback:
	.\scripts/tests/simulation_client.lua:152: in function 'sendEventPacket'
	.\scripts/tests/simulation_client.lua:214: in function 'eventUpdate'
	.\scripts/tests/simulation_client.lua:189: in function 'expectEvent'
	.\scripts/tests/simulation_client.lua:69: in function 'trigger'
	.\scripts/tests/simulation_client.lua:291: in function 'gotoAndTriggerEntity'
	.\scripts/tests/simulation_client.lua:371: in function 'enterBcnmViaNpc'
	...
	.../GitHub/lsb/build/luarocks/share/lua/5.1/busted\core.lua:190: in function 'safe'
	.../GitHub/lsb/build/luarocks/share/lua/5.1/busted\core.lua:326: in function 'execute'
	...GitHub/lsb/build/luarocks/share/lua/5.1/busted\block.lua:155: in function 'execute'
	.../GitHub/lsb/build/luarocks/share/lua/5.1/busted/init.lua:7: in function 'executor'
	.../GitHub/lsb/build/luarocks/share/lua/5.1/busted\core.lua:326: in function <.../GitHub/lsb/build/luarocks/share/lua/5.1/busted\core.lua:326>

Logs for test should defeat Archduke Kam'lanaut

[23:28:39][warn][ CLuaBaseEntity::addMission:7894] Lua::addMission: player has a current mission (3)
[23:28:39][debu][     CLuaSimClient::gotoZone:242] Going to zoneId: 179
[23:28:39][warn][          zoneutils::GetZone:112] Invalid zone requested: 179
[23:28:39][debu][     CLuaSimClient::gotoZone:246] Zone is not currently loaded, loading it now
[23:28:39][debu][    Async::setThreadpoolSize:109] Setting async thread pool size to 31
[23:28:39][info][        zoneutils::LoadZones:751] Loading 1 zones
[23:28:39][debu][                  Async::wait:86] Waiting for async 2 tasks to complete on 31 workers
[23:28:39][debu][                  Async::wait:95] All async tasks completed
[23:28:39][info][      zoneutils::LoadNPCList:275] Loading NPCs
[23:28:39][debu][                  Async::wait:86] Waiting for async 1 tasks to complete on 31 workers
[23:28:39][debu][                  Async::wait:95] All async tasks completed
[23:28:39][info][      zoneutils::LoadNPCList:367] Loading NPC scripts
[23:28:39][info][      zoneutils::LoadMOBList:397] Loading Mobs
[23:28:39][debu][                  Async::wait:86] Waiting for async 1 tasks to complete on 31 workers
[23:28:39][debu][                  Async::wait:95] All async tasks completed
[23:28:39][info][      zoneutils::LoadMOBList:646] Loading Mob scripts
[23:28:40][debu][    Async::setThreadpoolSize:109] Setting async thread pool size to 1
[23:28:40][debu][      IPCClient::sendMessage:107] Sending message: CharZone
[23:28:40][debu][ntities::DecreaseZoneCounter:589] CZone:: Chamber_of_Oracles DecreaseZoneCounter <0> T20000000
[23:28:40][debu][LuaSimClient::sendZonePackets:89] Destroying PChar and reloading
[23:28:40][debu][LuaSimClient::sendZonePackets:95] Sending login packet
[23:28:40][debu][LuaSimClient::sendBasicPacket:60] C2S Packet 0x00A
[23:28:40][debu][     CZoneEntities::InsertPC:225] CZone:: Stellar_Fulcrum IncreaseZoneCounter <1> T20000000
[23:28:40][debu][uaSimClient::sendZonePackets:103] Ticking once to process zone in
[23:28:40][debu][        CLuaSimulation::tick:111] Ticking world
[23:28:40][debu][        CLuaSimulation::tick:114] Moving clock offset forward and executing tasks
[23:28:40][debu][ldHandler::HandleBattlefields:79] [CBattlefieldHandler]HandleBattlefields cleaned up Battlefield through_the_quicksand_caves
[23:28:40][debu][        CLuaSimulation::tick:119] Ticking clients
[23:28:40][debu][         CLuaSimClient::tick:175] Ticking client
[23:28:40][debu][        CLuaSimulation::tick:125] Executing tasks
[23:28:40][debu][        CLuaSimulation::tick:111] Ticking world
[23:28:40][debu][        CLuaSimulation::tick:114] Moving clock offset forward and executing tasks
[23:28:40][debu][        CLuaSimulation::tick:119] Ticking clients
[23:28:40][debu][         CLuaSimClient::tick:175] Ticking client
[23:28:40][debu][        CLuaSimulation::tick:125] Executing tasks
[23:28:40][info][                   lua_print:216] Sending event finish packet for event ID: 0
[23:28:40][debu][LuaSimClient::sendBasicPacket:60] C2S Packet 0x05B
[23:28:40][debu][LuaSimClient::sendBasicPacket:60] C2S Packet 0x01A
[23:28:40][info][                   lua_print:216] Sending event update packet for event ID: 32000
[  FAILED  ] scripts/tests/suites\missions\rotz.lua:243: Zilart Missions ZM8 - Return to Delkfutt's Tower should defeat Archduke Kam'lanaut (797.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:261: Zilart Missions ZM9 to ZM13 should complete ZM9 - Ro'Maeve
[       OK ] scripts/tests/suites\missions\rotz.lua:261: Zilart Missions ZM9 to ZM13 should complete ZM9 - Ro'Maeve (32.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:270: Zilart Missions ZM9 to ZM13 should complete ZM10 - The Temple of Desolation
[       OK ] scripts/tests/suites\missions\rotz.lua:270: Zilart Missions ZM9 to ZM13 should complete ZM10 - The Temple of Desolation (750.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:280: Zilart Missions ZM9 to ZM13 should complete ZM11 - The Hall of the Gods
[       OK ] scripts/tests/suites\missions\rotz.lua:280: Zilart Missions ZM9 to ZM13 should complete ZM11 - The Hall of the Gods (15.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:290: Zilart Missions ZM9 to ZM13 should complete ZM12 - The Mithra and the Crystal
[       OK ] scripts/tests/suites\missions\rotz.lua:290: Zilart Missions ZM9 to ZM13 should complete ZM12 - The Mithra and the Crystal (2063.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:317: Zilart Missions ZM9 to ZM13 should complete ZM13 - The Gate of the Gods
[       OK ] scripts/tests/suites\missions\rotz.lua:317: Zilart Missions ZM9 to ZM13 should complete ZM13 - The Gate of the Gods (1234.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:337: Zilart Missions ZM14 - Ark Angels via Divine Might should complete Divine Might battle
[       OK ] scripts/tests/suites\missions\rotz.lua:337: Zilart Missions ZM14 - Ark Angels via Divine Might should complete Divine Might battle (2750.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:363: Zilart Missions ZM15 to ZM17 - Final Missions should complete ZM15 - The Sealed Shrine
[       OK ] scripts/tests/suites\missions\rotz.lua:363: Zilart Missions ZM15 to ZM17 - Final Missions should complete ZM15 - The Sealed Shrine (1234.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:380: Zilart Missions ZM15 to ZM17 - Final Missions should complete ZM16 - The Celestial Nexus
[       OK ] scripts/tests/suites\missions\rotz.lua:380: Zilart Missions ZM15 to ZM17 - Final Missions should complete ZM16 - The Celestial Nexus (1297.00 ms)
[ RUN      ] scripts/tests/suites\missions\rotz.lua:411: Zilart Missions ZM15 to ZM17 - Final Missions should complete ZM17 - Awakening
[       OK ] scripts/tests/suites\missions\rotz.lua:411: Zilart Missions ZM15 to ZM17 - Final Missions should complete ZM17 - Awakening (1250.00 ms)
[----------] 23 tests from scripts/tests/suites\missions\rotz.lua (17594.00 ms total)

[----------] Global test environment teardown.
[==========] 23 tests from 20 test files ran. (17610.00 ms total)
[  PASSED  ] 22 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] scripts/tests/suites\missions\rotz.lua:243: Zilart Missions ZM8 - Return to Delkfutt's Tower should defeat Archduke Kam'lanaut

 1 FAILED TEST
```

### junit
`--output junit` will produce a JUnit XML file.

A `xi_test.xml` file will be created at the end of the run, next to the `xi_test` binary.

```
<testsuites errors='0' tests='1' skip='0' time='1.13' failures='0'>
	<testsuite errors='0' time='1.13' name='Run 1 of 1' skip='0' timestamp='2025-06-27T23:18:41' tests='1' failures='0'>
		<testcase classname='scripts/tests/suites\jobs.bst_lua:11' time='0.39' name='BST charmed mobs uncharms upon zoning'/>
	</testsuite>
</testsuites>
```

## Directory structure
Tests must be located in `scripts/tests/suites`, if possible nested in the appropriate folders pertaining to their kind.

Create subfolders as needed so that individual test files remain relatively short.

Examples:
- `scripts/tests/suites/missions/cop.lua`
- `scripts/tests/suites/jobs/brd.lua`
- `scripts/tests/suites/systems/magic/immunobreak.lua`
- `scripts/tests/suites/systems/magic/magicburst.lua`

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

`describe` blocks can be nested to provide a human-readable delineation between different tests, or to support different `setup/teardowns` for each blocks.

## Test names

Test names are a concatenation of each `describe` block. Care should be taken to ensure the resulting fully qualified name is an intelligible English sentence that conveys the right amount of context.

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
You may optionally specify one or more tags in the test name. These can be used to selectively include or exclude tests when running `xi_test`.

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

By default, both tests would be run but by passing special arguments to `xi_test` they could be filtered for inclusion/exclusive.

```shell
# Will run every tests except those tagged with #long
xi_test --exclude-tags long

# Will run only tests tagged with #magic
xi_test --tags magic
```

Arguments can be mixed in different ways, described in the "Arguments" section of this document.

## Designing a good test
Before writing any code, think about _what_ you are attempting to test and how you will go about it. 

The framework is flexible enough to allow testing in various ways:
1. By simulating a FFXI client emitting packets to the server
2. By making use of existing Lua bindings and performing assertions

As an example if you wanted to test the magic system, you could either test against the Lua functions or emulate a client casting Stone. 

Generally, testing using client emulation is going to be the preferred way but intricate systems will benefit from also testing directly the inner functions.

Reusing the magic system example, given the amount of calculations and parameters that go into calculating the final value, it would be saner to test directly each function than to rely on a simulated Stone cast.

Keep in mind that a few good tests are better than a lot of noisy tests.

# Testing guide
## Setup / Teardown
It is possible to define `setup` / `teardown` steps in a test suite.

`setup` and `teardown` either run once, or for every test case depending on how they have been defined.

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
- `teardown` will execute at the end of the current `define` block.

## Manipulating the world state
The `SimulationWorld` class exposes various controls to modify the world state. It is available through the global `xi.test.world`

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
Moves the world forward a certain amount of ticks (default 1). If using actions that only update world state on ticks, you will need to use it explicitly.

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
Explicitly ask the map server to load a given zone. In most cases it is not necessary as it is handled behind the scene when the player is moved across zones. 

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
quest_interaction.lua:27: Expected quest to have status (string) 'QUEST_COMPLETED (2)', but found (string) 'QUEST_ACCEPTED (1)'.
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
    local s = spy.on(xi.spells.damage, 'calculateDayAndWeather')
    player:setMod(xi.mod.FORCE_EARTH_DWBONUS, 1)
    player:setWeather(xi.weather.SAND_STORM)
    
    -- This sends a packet.
    client:useSpell(mob, xi.magic.spell.STONE)

    
    -- Assert that the function was called. Optional parameter specify count.
    assert.spy(s).was.called()
    
    -- Assert that the function returned 1.25
    assert.spy(s).returned_with(1.25)

    -- Parameters can also be asserted
    assert.spy(s).was.called_with(xxx, xi.magic.spell.STONE, false)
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