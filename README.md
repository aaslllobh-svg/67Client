-- Hub v5 Universal | Interface: WindUI original (loadstring)
-- Funciona em qualquer jogo: nao usa PlaceId nem JobId nem server hop.
-- Salve este arquivo na pasta workspace do executor como Hub_v5.lua
-- (so e necessario para recarregar o script sozinho apos trocar de mar)

print("[Hub] script iniciado")
for _, old in ipairs({ "HubUnload", "BFHubUnload" }) do
    local f = getgenv()[old]
    if f then
        pcall(f)
        getgenv()[old] = nil
    end
end

if not game:IsLoaded() then game.Loaded:Wait() end

----------------------------------------------------------------
-- WindUI: carregada e janela criada ANTES de qualquer aba/componente
----------------------------------------------------------------
print("[Hub] baixando a WindUI...")
local WindUI
for _, url in ipairs({
    "https://raw.githubusercontent.com/Footagesus/WindUI/main/dist/main.lua",
    "https://github.com/Footagesus/WindUI/releases/latest/download/main.lua",
}) do
    local okGet, src = pcall(function() return game:HttpGet(url) end)
    if okGet and type(src) == "string" and #src > 1000 then
        local fn, cerr = loadstring(src)
        if fn then
            local okRun, lib = pcall(fn)
            if okRun and type(lib) == "table" then
                WindUI = lib
                break
            end
            warn("[Hub] erro ao executar a WindUI: " .. tostring(lib))
        else
            warn("[Hub] erro ao compilar a WindUI: " .. tostring(cerr))
        end
    else
        warn("[Hub] HttpGet falhou em " .. url .. ": " .. tostring(src))
    end
end
if not WindUI then
    warn("[Hub] WindUI nao carregou (HttpGet bloqueado ou sem internet).")
    return
end
print("[Hub] WindUI carregada")

local Window
do
    local cam = workspace.CurrentCamera
    local vp = cam and cam.ViewportSize or Vector2.new(800, 450)
    local w = math.floor(math.min(580, vp.X * 0.92))
    local h = math.floor(math.min(460, vp.Y * 0.85))
    local configs = {
        { Title = "Hub v5 | Universal", Author = "v5", Folder = "Hub", Size = UDim2.fromOffset(w, h), Theme = "Dark",
          SideBarWidth = (w < 500) and 130 or 200, ToggleKey = Enum.KeyCode.RightShift },
        { Title = "Hub v5 | Universal", Folder = "Hub", Size = UDim2.fromOffset(w, h), Theme = "Dark" },
        { Title = "Hub v5 | Universal" },
    }
    for i, cfg in ipairs(configs) do
        local okWin, res = pcall(WindUI.CreateWindow, WindUI, cfg)
        if okWin and res then
            Window = res
            break
        end
        warn("[Hub] CreateWindow (tentativa " .. i .. ") falhou: " .. tostring(res))
    end
    if not Window then return end
end
print("[Hub] janela criada")
pcall(function() Window:Open() end)
-- descarregador provisorio (o completo e registrado no fim do script)
getgenv().HubUnload = function() pcall(function() Window:Destroy() end) end

local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local VirtualUser = game:GetService("VirtualUser")
local VIM = game:GetService("VirtualInputManager")
local CollectionService = game:GetService("CollectionService")
local CoreGui = game:GetService("CoreGui")

local lp = Players.LocalPlayer

-- universal: recursos do Blox Fruits so agem se existirem no jogo
local CommF
do
    local remotes = RS:FindFirstChild("Remotes")
    CommF = remotes and remotes:FindFirstChild("CommF_")
    if not CommF then
        CommF = { InvokeServer = function() return nil end }
    end
end

----------------------------------------------------------------
-- estado e limpeza
----------------------------------------------------------------
local State = {
    -- farm
    Farm = false, FarmMode = "Por nivel", Quest = true, Bring = false, Haki = true,
    TweenSpeed = 250, Height = 25,
    SelectedMob = nil, CustomMob = "",
    -- combate
    Weapon = "Melee", WeaponName = "", FastAttack = true, AttackDelay = 0.1, AttackRange = 55,
    AttackMethod = "Automatico",
    HitMobs = true, HitPlayers = false, IgnoreFriends = true,
    UseSkills = false, SkillDelay = 0.6, Skill = { Z = true, X = true, C = true, V = true, F = false },
    -- frutas
    FruitESP = false, FruitCollect = false, FruitBring = true, FruitStore = false, FruitNotify = true,
    Gacha = false, GachaDelay = 3, GachaWanted = "",
    -- stats / player
    AutoStats = false, StatAmount = 15,
    Speed = false, SpeedValue = 50, InfJump = false, Noclip = false, PlayerESP = false,
    -- pvp
    Aura = false, BountyOn = false, BountyHeight = 18, BountyMaxTime = 20,
    -- raid
    RaidOn = false, RaidChip = "Flame",
    -- raca
    RaceV3 = false, RaceV4 = false,
    -- mar
    SeaLeviathan = false, SeaBeast = false, SeaMobs = false, SeaHeight = 30,
    AutoSit = false, AutoSail = false, BoatSpeed = 150, Boat = "PirateBrigade", BoatCustom = "",
    -- loja
    LegBuy = false,
    -- itens
    ChestOn = false, AccOn = false, AccRank = "",
    -- auto level / mares
    AutoLevel = false, AutoSea = true, MaxLevel = 2800,
    -- stats
    StatSel = { Melee = true, Defense = false, Sword = false, Gun = false, ["Blox Fruit"] = false },
    ResetMethod = "Fragmentos",
    -- raca / ossos / soul guitar
    RaceRoll = false, RaceMethod = "Fragmentos", RaceDelay = 2,
    RaceWant = { Human = false, Skypiea = false, Fishman = false, Mink = false, Ghoul = false, Cyborg = false, Draco = false },
    BoneRoll = false, BoneDelay = 0.6,
    SoulGuitar = false,
}
local Ctl = {} -- referencias dos controles da WindUI
local Travel = { active = false }
local alive_flag = true
local conns = {}
local function track(c) conns[#conns + 1] = c return c end

-- pasta dos marcadores de ESP no mundo (BillboardGui sobre frutas/players; nao e menu)
local function guiContainer()
    local ok, h = pcall(function() return gethui and gethui() end)
    if ok and h then return h end
    return CoreGui
end
local espFolder = Instance.new("Folder")
espFolder.Name = "HubESP"
if not pcall(function() espFolder.Parent = guiContainer() end) then
    pcall(function() espFolder.Parent = lp:WaitForChild("PlayerGui") end)
end

----------------------------------------------------------------
-- helpers
----------------------------------------------------------------
local function getHRP()
    local c = lp.Character
    return c and c:FindFirstChild("HumanoidRootPart")
end
local function getHum()
    local c = lp.Character
    return c and c:FindFirstChildOfClass("Humanoid")
end
local function isAlive()
    local h = getHum()
    return h ~= nil and h.Health > 0
end
local function getEnemies()
    return workspace:FindFirstChild("Enemies")
end

-- avisos removidos: notify nao faz nada
local function notify() end

local function queueReload()
    pcall(function()
        if queue_on_teleport and isfile and isfile("Hub_v5.lua") then
            queue_on_teleport('loadstring(readfile("Hub_v5.lua"))()')
        end
    end)
end

local Moving = false

local function setHold(on)
    local r = getHRP()
    if not r then return end
    local bv = r:FindFirstChild("BFHold")
    if on and not bv then
        bv = Instance.new("BodyVelocity")
        bv.Name = "BFHold"
        bv.MaxForce = Vector3.new(1e9, 1e9, 1e9)
        bv.Velocity = Vector3.new(0, 0, 0)
        bv.Parent = r
    elseif (not on) and bv then
        bv:Destroy()
    end
end

-- tween sem ancorar o personagem (o jogo recusa hits de personagem ancorado)
local function tweenTo(cf, abortFn)
    local r = getHRP()
    if not r then return false end
    local dist = (r.Position - cf.Position).Magnitude
    if dist < 4 then
        r.CFrame = cf
        return true
    end
    Moving = true
    setHold(true)
    local tw = TweenService:Create(r, TweenInfo.new(dist / State.TweenSpeed, Enum.EasingStyle.Linear), { CFrame = cf })
    local done = false
    local c = tw.Completed:Connect(function() done = true end)
    tw:Play()
    while not done do
        if (abortFn and abortFn()) or not isAlive() or not alive_flag then
            tw:Cancel()
            break
        end
        task.wait()
    end
    c:Disconnect()
    Moving = false
    return done
end

local function findNPC(pattern)
    local folder = workspace:FindFirstChild("NPCs")
    if not folder then return nil end
    for _, n in ipairs(folder:GetChildren()) do
        if n.Name:lower():find(pattern, 1, true) and n:IsA("PVInstance") then return n end
    end
    return nil
end

----------------------------------------------------------------
-- tabela de quests (Sea 1, 2 e 3)
----------------------------------------------------------------
local Quests = {}
local function Q(min, max, mob, quest, qlvl, qpos, mpos)
    Quests[#Quests + 1] = { min = min, max = max, mob = mob, quest = quest, qlvl = qlvl, qpos = qpos, mpos = mpos, key = tostring(quest) .. tostring(qlvl) .. mob }
end

do
    local bandit = CFrame.new(1060.9383544922, 16.455066680908, 1547.7841796875)
    local jungle = CFrame.new(-1601.6553955078, 36.85213470459, 153.38809204102)
    local buggy = CFrame.new(-1140.1761474609, 4.752049446106, 3827.4057617188)
    local desert = CFrame.new(894.488647, 5.14000702, 4392.43359)
    local snow = CFrame.new(1389.74451, 88.1519318, -1298.90796)
    local marine = CFrame.new(-5039.58643, 27.3500385, 4324.68018)
    local sky = CFrame.new(-4839.53027, 716.368591, -2619.44165)

    Q(1, 9, "Bandit", "BanditQuest1", 1, bandit, CFrame.new(1038.5533447266, 41.296249389648, 1576.5098876953))
    Q(10, 14, "Monkey", "JungleQuest", 1, jungle, CFrame.new(-1448.1446533203, 50.851993560791, 63.60718536377))
    Q(15, 29, "Gorilla", "JungleQuest", 2, jungle, CFrame.new(-1142.6488037109, 40.462348937988, -515.39227294922))
    Q(30, 39, "Pirate", "BuggyQuest1", 1, buggy, CFrame.new(-1201.0881347656, 40.628940582275, 3857.5966796875))
    Q(40, 59, "Brute", "BuggyQuest1", 2, buggy, CFrame.new(-1387.5324707031, 24.592035293579, 4100.9575195313))
    Q(60, 74, "Desert Bandit", "DesertQuest", 1, desert, CFrame.new(984.99896240234, 16.109552383423, 4417.91015625))
    Q(75, 89, "Desert Officer", "DesertQuest", 2, desert, CFrame.new(1547.1510009766, 14.452038764954, 4381.8002929688))
    Q(90, 99, "Snow Bandit", "SnowQuest", 1, snow, CFrame.new(1356.3028564453, 105.76865386963, -1328.2418212891))
    Q(100, 119, "Snowman", "SnowQuest", 2, snow, CFrame.new(1218.7956542969, 138.01184082031, -1488.0262451172))
    Q(120, 149, "Chief Petty Officer", "MarineQuest2", 1, marine, CFrame.new(-4931.1552734375, 65.793113708496, 4121.8393554688))
    Q(150, 174, "Sky Bandit", "SkyQuest", 1, sky, CFrame.new(-4955.6411132813, 365.46365356445, -2908.1865234375))
    Q(175, 189, "Dark Master", "SkyQuest", 2, sky, CFrame.new(-5148.1650390625, 439.04571533203, -2332.9611816406))
    Q(190, 209, "Prisoner", "PrisonerQuest", 1)
    Q(210, 249, "Dangerous Prisoner", "PrisonerQuest", 2)
    Q(250, 274, "Toga Warrior", "ColosseumQuest", 1)
    Q(275, 299, "Gladiator", "ColosseumQuest", 2)
    Q(300, 324, "Military Soldier", "MagmaQuest", 1)
    Q(325, 374, "Military Spy", "MagmaQuest", 2)
    Q(375, 399, "Fishman Warrior", "FishmanQuest", 1)
    Q(400, 449, "Fishman Commando", "FishmanQuest", 2)
    Q(450, 474, "God's Guard", "SkyExp1Quest", 1)
    Q(475, 524, "Shanda", "SkyExp1Quest", 2)
    Q(525, 549, "Royal Squad", "SkyExp2Quest", 1)
    Q(550, 624, "Royal Soldier", "SkyExp2Quest", 2)
    Q(625, 649, "Galley Pirate", "FountainQuest", 1)
    Q(650, 699, "Galley Captain", "FountainQuest", 2)
end
do
    local area1 = CFrame.new(-427.72567749023, 72.99634552002, 1835.9426269531)
    local area2 = CFrame.new(635.61151123047, 73.096351623535, 917.81298828125)
    local marine3 = CFrame.new(-2441, 73, -3219)
    local forgotten = CFrame.new(-3056, 240, -10145)

    Q(700, 724, "Raider", "Area1Quest", 1, area1, CFrame.new(-737.026123, 39.1748352, 2392.57959))
    Q(725, 774, "Mercenary", "Area1Quest", 2, area1, CFrame.new(-849.7936401367188, 122.47102355957031, 1481.407470703125))
    Q(775, 799, "Swan Pirate", "Area2Quest", 1, area2, CFrame.new(685.5987548828125, 72.9854965209961, 1284.5538330078125))
    Q(800, 874, "Factory Staff", "Area2Quest", 2, area2)
    Q(875, 899, "Marine Lieutenant", "MarineQuest3", 1, marine3)
    Q(900, 949, "Marine Captain", "MarineQuest3", 2, marine3)
    Q(950, 974, "Zombie", "ZombieQuest", 1)
    Q(975, 999, "Vampire", "ZombieQuest", 2)
    Q(1000, 1049, "Snow Trooper", "SnowMountainQuest", 1)
    Q(1050, 1099, "Winter Warrior", "SnowMountainQuest", 2)
    Q(1100, 1124, "Lab Subordinate", "IceSideQuest", 1)
    Q(1125, 1174, "Horned Warrior", "IceSideQuest", 2)
    Q(1175, 1224, "Magma Ninja", "FireSideQuest", 1)
    Q(1225, 1249, "Lava Pirate", "FireSideQuest", 2)
    Q(1250, 1274, "Ship Deckhand", "ShipQuest1", 1)
    Q(1275, 1299, "Ship Engineer", "ShipQuest1", 2)
    Q(1300, 1324, "Ship Steward", "ShipQuest2", 1)
    Q(1325, 1349, "Ship Officer", "ShipQuest2", 2)
    Q(1350, 1374, "Arctic Warrior", "FrostQuest", 1)
    Q(1375, 1424, "Snow Lurker", "FrostQuest", 2)
    Q(1425, 1449, "Sea Soldier", "ForgottenQuest", 1, forgotten)
    Q(1450, 1499, "Water Fighter", "ForgottenQuest", 2, forgotten)
end
do
    local port = CFrame.new(-289.61752319336, 43.819011688232, 5580.0903320313)
    local amazon = CFrame.new(5834, 51, -1103)

    Q(1500, 1524, "Pirate Millionaire", "PiratePortQuest", 1, port, CFrame.new(-459.04425048828125, 43.7557373046875, 5547.62646484375))
    Q(1525, 1574, "Pistol Billionaire", "PiratePortQuest", 2, port)
    Q(1575, 1599, "Dragon Crew Warrior", "AmazonQuest", 1, amazon)
    Q(1600, 1624, "Dragon Crew Archer", "AmazonQuest", 2, amazon)
    Q(1625, 1649, "Female Islander", "AmazonQuest2", 1)
    Q(1650, 1699, "Giant Islander", "AmazonQuest2", 2)
    Q(1700, 1724, "Marine Commodore", "MarineTreeIsland", 1)
    Q(1725, 1774, "Marine Rear Admiral", "MarineTreeIsland", 2)
    Q(1775, 1799, "Fishman Raider", "DeepForestIsland3", 1)
    Q(1800, 1824, "Fishman Captain", "DeepForestIsland3", 2)
    Q(1825, 1849, "Forest Pirate", "DeepForestIsland", 1)
    Q(1850, 1899, "Mythological Pirate", "DeepForestIsland", 2)
    Q(1900, 1924, "Jungle Pirate", "DeepForestIsland2", 1)
    Q(1925, 1974, "Musketeer Pirate", "DeepForestIsland2", 2)
    Q(1975, 1999, "Reborn Skeleton", "HauntedQuest1", 1)
    Q(2000, 2024, "Living Zombie", "HauntedQuest1", 2)
    Q(2025, 2049, "Demonic Soul", "HauntedQuest2", 1)
    Q(2050, 2074, "Posessed Mummy", "HauntedQuest2", 2)
    Q(2075, 2099, "Peanut Scout", "NutsIslandQuest", 1)
    Q(2100, 2124, "Peanut President", "NutsIslandQuest", 2)
    Q(2125, 2149, "Ice Cream Chef", "IceCreamIslandQuest", 1)
    Q(2150, 2199, "Ice Cream Commander", "IceCreamIslandQuest", 2)
    Q(2200, 2224, "Cookie Crafter", "CakeQuest1", 1)
    Q(2225, 2249, "Cake Guard", "CakeQuest1", 2)
    Q(2250, 2274, "Baking Staff", "CakeQuest2", 1)
    Q(2275, 2299, "Head Baker", "CakeQuest2", 2)
    Q(2300, 2324, "Cocoa Warrior", "ChocQuest1", 1)
    Q(2325, 2349, "Chocolate Bar Battler", "ChocQuest1", 2)
    Q(2350, 2374, "Sweet Thief", "ChocQuest2", 1)
    Q(2375, 2399, "Candy Rebel", "ChocQuest2", 2)
    Q(2400, 2424, "Candy Pirate", "CandyQuest1", 1)
    Q(2425, 2449, "Snow Demon", "CandyQuest1", 2)
    Q(2450, 2474, "Isle Outlaw", "TikiQuest1", 1)
    Q(2475, 2524, "Island Boy", "TikiQuest1", 2)
    Q(2525, 2549, "Sun-kissed Warrior", "TikiQuest2", 1)
    Q(2550, 2574, "Isle Champion", "TikiQuest2", 2)
    Q(2575, 2599, "Serpent Hunter", "TikiQuest3", 1)
    Q(2600, 9999, "Skull Slayer", "TikiQuest3", 2)
end

local function entryForLevel()
    local lvl = lp.Data.Level.Value
    if Quests[1] and lvl < Quests[1].min then return Quests[1] end
    for _, q in ipairs(Quests) do
        if lvl >= q.min and lvl <= q.max then return q end
    end
    return Quests[#Quests]
end

local function entryByMob(mob)
    for _, q in ipairs(Quests) do
        if q.mob == mob then return q end
    end
    return nil
end

local function mobNames()
    local list, seen = {}, {}
    for _, q in ipairs(Quests) do
        if not seen[q.mob] then seen[q.mob] = true list[#list + 1] = q.mob end
    end
    if #list == 0 then list[1] = "Digite no campo abaixo" end
    return list
end

local function matches(inst, mob)
    local n = inst.Name
    return n == mob or n:sub(1, #mob + 1) == mob .. " "
end

local function nearestEnemy(mob)
    local r = getHRP()
    local folder = getEnemies()
    if not (r and folder) then return nil end
    local best, bd
    for _, e in ipairs(folder:GetChildren()) do
        local eh = e:FindFirstChild("Humanoid")
        local er = e:FindFirstChild("HumanoidRootPart")
        if eh and er and eh.Health > 0 and (mob == nil or matches(e, mob)) then
            local d = (er.Position - r.Position).Magnitude
            if not bd or d < bd then best, bd = e, d end
        end
    end
    return best
end

local function spawnPos(mob)
    local wo = workspace:FindFirstChild("_WorldOrigin")
    local folder = wo and wo:FindFirstChild("EnemySpawns")
    if not folder then return nil end
    local r = getHRP()
    local best, bd
    for _, s in ipairs(folder:GetChildren()) do
        if s:IsA("PVInstance") and matches(s, mob) then
            local p = s:GetPivot().Position
            local d = r and (p - r.Position).Magnitude or 0
            if not bd or d < bd then best, bd = p, d end
        end
    end
    return best
end

local worldCache = 0
-- detecta o sea pelos mobs existentes (sem PlaceId); 0 = jogo desconhecido
local function getWorld()
    if worldCache ~= 0 then return worldCache end
    if spawnPos("Bandit") or spawnPos("Monkey") then worldCache = 1
    elseif spawnPos("Raider") or spawnPos("Mercenary") then worldCache = 2
    elseif spawnPos("Pirate Millionaire") or spawnPos("Pistol Billionaire") then worldCache = 3 end
    return worldCache
end

local npcCache = {}
local function norm(s) return (s:lower():gsub("[^%w]", "")) end
local function findQuestPos(quest)
    if npcCache[quest] then return npcCache[quest] end
    local folder = workspace:FindFirstChild("NPCs")
    if not folder then return nil end
    local base = norm(quest)
    for _, n in ipairs(folder:GetChildren()) do
        if norm(n.Name):find(base, 1, true) and n:IsA("PVInstance") then
            npcCache[quest] = n:GetPivot()
            return npcCache[quest]
        end
    end
    return nil
end

-- quests lidas do proprio jogo (robusto a mudancas, ex.: rework do Sea 1)
local DynQuests, dynBuilt = nil, false
local function cleanMob(n) return (tostring(n):gsub("%s*%[.-%]", "")) end

local function buildDynQuests()
    if dynBuilt then return DynQuests end
    dynBuilt = true
    local ok, mod = pcall(function() return require(RS:WaitForChild("Quests", 5)) end)
    if not ok or type(mod) ~= "table" then return nil end
    local list = {}
    for qname, levels in pairs(mod) do
        if type(qname) == "string" and type(levels) == "table" then
            for idx, data in pairs(levels) do
                if type(data) == "table" and tonumber(data.LevelReq) and type(data.Task) == "table" then
                    for taskName in pairs(data.Task) do
                        if type(taskName) == "string" then
                            local mob = cleanMob(taskName)
                            list[#list + 1] = { min = tonumber(data.LevelReq), quest = qname, qlvl = idx, mob = mob, key = qname .. tostring(idx) .. mob }
                        end
                        break
                    end
                end
            end
        end
    end
    table.sort(list, function(a, b) return a.min < b.min end)
    DynQuests = list
    return DynQuests
end

local function dynEntryForLevel()
    local list = buildDynQuests()
    if not list or #list == 0 then return nil end
    local lvl = lp.Data.Level.Value
    local best
    for _, q in ipairs(list) do
        if q.min <= lvl and spawnPos(q.mob) then
            if not best or q.min > best.min then best = q end
        end
    end
    if best and getWorld() ~= 1 then
        local st = entryByMob(best.mob)
        if st and st.quest == best.quest then
            best.qpos = st.qpos
            best.mpos = st.mpos
        end
    end
    return best
end

local function bringMobs(mob, pos)
    local folder = getEnemies()
    if not folder then return end
    pcall(function() sethiddenproperty(lp, "SimulationRadius", math.huge) end)
    for _, e in ipairs(folder:GetChildren()) do
        local eh = e:FindFirstChild("Humanoid")
        local er = e:FindFirstChild("HumanoidRootPart")
        if eh and er and eh.Health > 0 and matches(e, mob) and (er.Position - pos).Magnitude <= 300 then
            er.CFrame = CFrame.new(pos)
            er.CanCollide = false
            eh.WalkSpeed = 0
        end
    end
end

local function questActive()
    local ok, v = pcall(function() return lp.PlayerGui.Main.Quest.Visible end)
    return ok and v == true
end

local function questTitle()
    local ok, txt = pcall(function() return lp.PlayerGui.Main.Quest.Container.QuestTitle.Title.Text end)
    return (ok and type(txt) == "string") and txt or ""
end

-- quest em andamento: devolve a entrada do mob dela (nao volta no NPC)
local function activeQuestEntry()
    if not questActive() then return nil end
    local title = questTitle()
    local best
    for _, q in ipairs(Quests) do
        if title:find(q.mob, 1, true) and (not best or #q.mob > #best.mob) then best = q end
    end
    local dl = buildDynQuests()
    if dl then
        for _, q in ipairs(dl) do
            if #q.mob > 0 and title:find(q.mob, 1, true) and (not best or #q.mob > #best.mob) then best = q end
        end
    end
    return best
end

----------------------------------------------------------------
-- frutas: busca e prioridade
----------------------------------------------------------------
local function isFruit(o)
    return (o:IsA("Tool") or o:IsA("Model")) and o.Name:find("Fruit") ~= nil and o:FindFirstChild("Handle") ~= nil
end

local fruitIgnore = {}
local function nearestFruit()
    local r = getHRP()
    if not r then return nil end
    local best, bd
    for _, o in ipairs(workspace:GetChildren()) do
        if isFruit(o) and (fruitIgnore[o] or 0) < tick() then
            local d = (o.Handle.Position - r.Position).Magnitude
            if not bd or d < bd then best, bd = o, d end
        end
    end
    return best
end

local function fruitPending()
    return State.FruitCollect and nearestFruit() ~= nil
end

----------------------------------------------------------------
-- raid helpers
----------------------------------------------------------------
local function raidLocations()
    local wo = workspace:FindFirstChild("_WorldOrigin")
    return wo and wo:FindFirstChild("Locations")
end

local function raidActive()
    local ok, v = pcall(function() return lp.PlayerGui.Main.Timer.Visible end)
    if ok and v == true then return true end
    local loc = raidLocations()
    return loc ~= nil and loc:FindFirstChild("Island 1") ~= nil
end

----------------------------------------------------------------
-- mar: helpers
----------------------------------------------------------------
local SeaMobNames = { "Shark", "Terrorshark", "Piranha", "Fish Crew Member" }

local function rootOf(m)
    return m:FindFirstChild("HumanoidRootPart") or m.PrimaryPart or m:FindFirstChildWhichIsA("BasePart", true)
end
local function hpOf(m)
    local h = m:FindFirstChildOfClass("Humanoid")
    if h then return h.Health end
    local v = m:FindFirstChild("Health")
    if v and v:IsA("ValueBase") then return v.Value end
    return 1
end

local function seaActive() return State.SeaLeviathan or State.SeaBeast or State.SeaMobs end

local function seaTargets()
    local out = {}
    local sb = workspace:FindFirstChild("SeaBeasts")
    if sb then
        for _, m in ipairs(sb:GetChildren()) do
            local isLev = m.Name:find("Leviathan") ~= nil
            if (isLev and State.SeaLeviathan) or ((not isLev) and State.SeaBeast) then
                out[#out + 1] = m
            end
        end
    end
    if State.SeaMobs then
        local folder = getEnemies()
        if folder then
            for _, e in ipairs(folder:GetChildren()) do
                for _, n in ipairs(SeaMobNames) do
                    if matches(e, n) then out[#out + 1] = e break end
                end
            end
        end
    end
    return out
end

----------------------------------------------------------------
-- COMBATE: fast attack (id calculado ou capturado) + clique de reserva
----------------------------------------------------------------
local Combat = {
    hitId = nil, hooked = false, combo = 0, capBad = false, compBad = false,
    snap = nil, mode = "click", announced = nil, cachedId = nil, cachedAt = -10, warnedTool = -100,
}
local PvPTarget = nil

-- no modo clique precisa ficar perto do mob; no fast attack pode atacar de longe
local function atkHeight(h)
    if Combat.mode == "click" then return 6 end
    return h
end

local function getNet()
    local mods = RS:FindFirstChild("Modules")
    local n = mods and mods:FindFirstChild("Net")
    if not n then return nil, nil end
    return n:FindFirstChild("RE/RegisterAttack"), n:FindFirstChild("RE/RegisterHit")
end

-- id calculado a partir do proprio jogo (nao precisa de hook)
local function computeSessionId()
    if (tick() - Combat.cachedAt) < 2 then return Combat.cachedId end
    Combat.cachedAt = tick()
    local ok, id = pcall(function()
        local send = getrenv()._G.SendHitsToServer
        local thread = getupvalues(send)[1]
        local a = tostring(lp.UserId):sub(2, 4)
        local b = tostring(thread):sub(11, 15)
        return a .. b
    end)
    if ok and type(id) == "string" and #id >= 6 then
        Combat.cachedId = id
    else
        Combat.cachedId = nil
    end
    return Combat.cachedId
end

-- plano B: captura o id real da chamada do proprio jogo (so instala se precisar)
local function ensureHook()
    if Combat.hooked then return end
    if not (hookmetamethod and getnamecallmethod) then return end
    local _, RegisterHit = getNet()
    if not RegisterHit then return end
    Combat.hooked = true
    local cc = checkcaller or function() return false end
    local wrap = newcclosure or function(f) return f end
    local old
    local function handler(self, ...)
        local method = getnamecallmethod()
        if alive_flag and method == "FireServer" and self == RegisterHit then
            pcall(function(...)
                if cc() then return end
                local a = table.pack(...)
                local id
                if a[4] ~= nil then
                    id = a[4]
                elseif a.n == 1 and type(a[1]) == "string" then
                    id = a[1]
                end
                if id ~= nil then
                    if id ~= Combat.hitId then Combat.capBad = false end
                    Combat.hitId = id
                end
            end, ...)
        end
        if old then return old(self, ...) end
        return self[method](self, ...)
    end
    local ok, res = pcall(function() return hookmetamethod(game, "__namecall", wrap(handler)) end)
    if ok then
        old = res
    else
        Combat.hooked = false
    end
end

local function isFishingRod(t)
    if not t then return false end
    local tip = t.ToolTip
    return (tip and (tostring(tip):find("Fishing") or tostring(tip):find("Rod"))) or t.Name:find("Rod") ~= nil
end

local function matchTool(t)
    if not t:IsA("Tool") then return false end
    if isFishingRod(t) then return false end
    if State.WeaponName ~= "" then return t.Name == State.WeaponName end
    return t.ToolTip == State.Weapon
end

local function equipWeapon()
    local h, c = getHum(), lp.Character
    if not (h and c) then return nil end
    for _, t in ipairs(c:GetChildren()) do
        if matchTool(t) then return t end
    end
    for _, t in ipairs(lp.Backpack:GetChildren()) do
        if matchTool(t) then
            h:EquipTool(t)
            return t
        end
    end
    return nil
end

local lastSkill = {}
local function pressKey(k)
    task.spawn(function()
        pcall(function()
            VIM:SendKeyEvent(true, k, false, game)
            task.wait(0.05)
            VIM:SendKeyEvent(false, k, false, game)
        end)
    end)
end

local function useSkills()
    if not State.UseSkills then return end
    for _, name in ipairs({ "Z", "X", "C", "V", "F" }) do
        if State.Skill[name] and (tick() - (lastSkill[name] or 0)) > State.SkillDelay then
            lastSkill[name] = tick()
            pressKey(Enum.KeyCode[name])
        end
    end
end

local function aimAt(pos)
    local cam = workspace.CurrentCamera
    if cam then cam.CFrame = CFrame.lookAt(cam.CFrame.Position, pos) end
end

local function clickAttack(pos)
    local tool = lp.Character and lp.Character:FindFirstChildOfClass("Tool")
    if pos and (State.Weapon == "Gun" or State.Weapon == "Blox Fruit" or State.UseSkills) then aimAt(pos) end
    local cam = workspace.CurrentCamera
    local cx = cam and (cam.ViewportSize.X / 2) or 640
    local cy = cam and (cam.ViewportSize.Y / 2) or 360
    pcall(function()
        VIM:SendMouseButtonEvent(cx, cy, 0, true, game, 0)
        VIM:SendMouseButtonEvent(cx, cy, 0, false, game, 0)
    end)
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:Button1Down(Vector2.new(cx, cy))
        VirtualUser:Button1Up(Vector2.new(cx, cy))
    end)
    if tool then pcall(function() tool:Activate() end) end
end

local function ensureHaki()
    local c = lp.Character
    if c and not c:FindFirstChild("HasBuso") then
        pcall(function() CommF:InvokeServer("Buso") end)
    end
end

local friendCache = {}
local function isFriend(p)
    if friendCache[p.UserId] == nil then
        local ok, res = pcall(function() return lp:IsFriendsWith(p.UserId) end)
        friendCache[p.UserId] = (ok and res == true) or false
    end
    return friendCache[p.UserId]
end

local function hitPart(model)
    return model:FindFirstChild("Head") or model:FindFirstChild("HumanoidRootPart")
end

local function collectTargets(range)
    local r = getHRP()
    if not r then return {} end
    local out = {}
    local function add(m)
        local h = m:FindFirstChildOfClass("Humanoid")
        local part = hitPart(m)
        if h and part and h.Health > 0 and (part.Position - r.Position).Magnitude <= range then
            out[#out + 1] = part
        end
    end
    if State.HitMobs then
        local folder = getEnemies()
        if folder then
            for _, e in ipairs(folder:GetChildren()) do add(e) end
        end
    end
    if State.HitPlayers then
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= lp and p.Character and not (State.IgnoreFriends and isFriend(p)) then add(p.Character) end
        end
    end
    if PvPTarget and PvPTarget.Character then add(PvPTarget.Character) end
    if seaActive() then
        for _, m in ipairs(seaTargets()) do
            local mr = rootOf(m)
            if mr and hpOf(m) > 0 and (mr.Position - r.Position).Magnitude <= range + 40 then
                out[#out + 1] = mr
            end
        end
    end
    return out
end

-- escolhe o id: calculado (sem hook) -> capturado (hook) -> nenhum (clique)
local function currentId()
    if State.AttackMethod == "Somente clique" then return nil, "clique" end
    local id = computeSessionId()
    if id and not Combat.compBad then return id, "calculado" end
    ensureHook()
    if Combat.hitId and not Combat.capBad then return Combat.hitId, "capturado" end
    return nil, "clique"
end

local function attackTick()
    local tool = equipWeapon()
    if not tool and (tick() - Combat.warnedTool) > 15 then
        Combat.warnedTool = tick()
        notify("Ataque", "Nenhuma arma '" .. (State.WeaponName ~= "" and State.WeaponName or State.Weapon) .. "' encontrada.", 5)
    end
    local tip = tool and tool.ToolTip or State.Weapon
    local melee = (tip == "Melee" or tip == "Sword")
    local id, method = currentId()
    local RegisterAttack, RegisterHit = getNet()
    local fast = State.FastAttack and melee and id ~= nil and tool ~= nil and RegisterAttack ~= nil and RegisterHit ~= nil
    Combat.mode = fast and "fast" or "click"
    Combat.method = method

    local targets = collectTargets(State.AttackRange)
    if #targets == 0 then return end

    if fast then
        Combat.combo = (Combat.combo % 4) + 1
        pcall(function() RegisterAttack:FireServer(0.4, Combat.combo) end)
        for _, part in ipairs(targets) do
            pcall(function() RegisterHit:FireServer(part, {}, nil, id) end)
        end
        -- calibracao: se o mob nao perde vida em 3s, troca de metodo
        local m = targets[1].Parent
        local h = m and m:FindFirstChildOfClass("Humanoid")
        local folder = getEnemies()
        if h and folder and m.Parent == folder then
            local s = Combat.snap
            if not s or s.model ~= m or s.method ~= method then
                Combat.snap = { model = m, hp = h.Health, t = tick(), method = method }
            elseif h.Health < s.hp then
                s.hp = h.Health
                s.t = tick()
            elseif (tick() - s.t) > 3 then
                if method == "calculado" then Combat.compBad = true
                elseif method == "capturado" then Combat.capBad = true end
                Combat.snap = nil
                notify("Ataque", "ID " .. method .. " nao causou dano. Trocando de metodo.", 4)
            end
        end
    else
        Combat.snap = nil
        clickAttack(targets[1].Position)
    end
    useSkills()
end

local function engineWanted()
    return State.Farm or State.Aura or State.BountyOn or State.RaidOn or seaActive() or Travel.active
end

local lastHaki = 0
task.spawn(function()
    while alive_flag do
        local want = engineWanted() and isAlive()
        if want then
            pcall(attackTick)
            if State.Haki and (tick() - lastHaki) > 3 then
                lastHaki = tick()
                ensureHaki()
            end
            if Combat.announced ~= Combat.mode then
                Combat.announced = Combat.mode
                notify("Ataque", Combat.mode == "fast" and ("Fast attack ativo (" .. tostring(Combat.method) .. ").") or "Modo clique (fica perto do mob).", 4)
            end
        end
        task.wait(State.AttackDelay)
    end
end)

-- noclip enquanto farma, coleta, se move ou se ligado
track(RunService.Stepped:Connect(function()
    if not (State.Farm or State.FruitCollect or State.Noclip or Moving or seaActive() or State.BountyOn or State.RaidOn or State.ChestOn or Travel.active) then return end
    local c = lp.Character
    if not c then return end
    for _, p in ipairs(c:GetDescendants()) do
        if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
    end
end))

local function anyActivity()
    return State.Farm or State.FruitCollect or seaActive() or State.BountyOn or State.RaidOn or State.ChestOn or Travel.active
end

----------------------------------------------------------------
-- loop de farm
----------------------------------------------------------------
local lastQuestTry = 0
local BonesMobs = { "Reborn Skeleton", "Living Zombie", "Demonic Soul", "Posessed Mummy" }

local function getTarget()
    if State.FarmMode == "Por nivel" then
        if State.Quest then
            local a = activeQuestEntry()
            if a then return a end
        end
        local d = dynEntryForLevel()
        if d then return d end
        if #Quests == 0 then return nil end
        return entryForLevel()
    elseif State.FarmMode == "Bones" then
        local pick = BonesMobs[1]
        for _, nm in ipairs(BonesMobs) do
            if nearestEnemy(nm) then pick = nm break end
        end
        return entryByMob(pick) or { mob = pick, key = "bones" .. pick }
    end
    local mob = (State.CustomMob ~= "" and State.CustomMob) or State.SelectedMob
    if not mob then return nil end
    return entryByMob(mob) or { mob = mob, key = "manual" .. mob }
end

local function farmStep()
    if fruitPending() then task.wait(0.3) return end
    if State.RaidOn and raidActive() then task.wait(0.5) return end
    if Travel.active then task.wait(0.3) return end
    local q = getTarget()
    if not q then
        notify("Farm", "Escolha um mob ou digite o nome no campo personalizado.", 4)
        State.Farm = false
        return
    end
    local function stop() return (not State.Farm) or fruitPending() end
    setHold(true)

    -- so vai no NPC se NAO existe quest ativa
    if State.Quest and q.quest and not questActive() then
        local qpos = q.qpos or findQuestPos(q.quest)
        if qpos and (tick() - lastQuestTry) > 4 then
            tweenTo(qpos, stop)
            if stop() then return end
            lastQuestTry = tick()
            pcall(function() CommF:InvokeServer("StartQuest", q.quest, q.qlvl) end)
            task.wait(0.5)
        end
    end

    local e = nearestEnemy(q.mob)
    if not e then
        local p = spawnPos(q.mob) or (q.mpos and q.mpos.Position)
        if p then
            tweenTo(CFrame.new(p + Vector3.new(0, atkHeight(State.Height) + 10, 0)), stop)
            task.wait(0.5)
            return
        end
        e = nearestEnemy(nil)
        if not e then task.wait(1) return end
    end

    local er, eh = e:FindFirstChild("HumanoidRootPart"), e:FindFirstChild("Humanoid")
    if not (er and eh) then return end

    while State.Farm and isAlive() and e.Parent and eh.Health > 0 and alive_flag and not fruitPending() do
        local r = getHRP()
        if not r then break end
        local above = er.Position + Vector3.new(0, atkHeight(State.Height), 0)
        if (r.Position - above).Magnitude > 60 then
            tweenTo(CFrame.new(above), stop)
        end
        if State.Bring then bringMobs(q.mob, er.Position) end
        r = getHRP()
        if not r then break end
        r.CFrame = CFrame.new(above) * CFrame.Angles(math.rad(-90), 0, 0)
        task.wait()
    end
end

task.spawn(function()
    while alive_flag do
        if State.Farm and isAlive() then
            pcall(farmStep)
        else
            if not anyActivity() and not Moving then setHold(false) end
            task.wait(0.3)
        end
        task.wait()
    end
end)

----------------------------------------------------------------
-- frutas: coletar (bring com fallback para tween), guardar, gacha
----------------------------------------------------------------
local function touchFruit(r, h)
    if firetouchinterest then
        pcall(function()
            firetouchinterest(r, h, 0)
            firetouchinterest(r, h, 1)
        end)
    end
end

local function pickupFruit(f)
    local h = f:FindFirstChild("Handle")
    local r = getHRP()
    if not (h and r) then return end
    local orig = h.CFrame
    local function abort() return not State.FruitCollect end
    if State.FruitBring then
        pcall(function() sethiddenproperty(lp, "SimulationRadius", math.huge) end)
        pcall(function() h.CFrame = r.CFrame end)
        touchFruit(r, h)
        task.wait(0.8)
        if f.Parent == workspace then
            pcall(function() h.CFrame = orig end)
            tweenTo(orig, abort)
            r = getHRP()
            if r and f.Parent == workspace and f:FindFirstChild("Handle") then touchFruit(r, f.Handle) end
            task.wait(0.4)
        end
    else
        tweenTo(orig, abort)
        r = getHRP()
        if r and f.Parent == workspace and f:FindFirstChild("Handle") then touchFruit(r, f.Handle) end
        task.wait(0.4)
    end
    if f.Parent == workspace then
        fruitIgnore[f] = tick() + 20 -- nao conseguiu pegar: tenta outra e volta depois
    end
end

task.spawn(function()
    while alive_flag do
        if State.FruitCollect and isAlive() then
            local f = nearestFruit()
            if f then
                pcall(pickupFruit, f)
                if not anyActivity() then setHold(false) end
            else
                task.wait(0.6)
            end
        else
            task.wait(0.5)
        end
        task.wait()
    end
end)

local function storeFruits()
    local count = 0
    local function try(t)
        if t:IsA("Tool") and t.Name:find("Fruit") then
            local name = t:GetAttribute("OriginalName") or t.Name
            pcall(function() CommF:InvokeServer("StoreFruit", name, t) end)
            count = count + 1
        end
    end
    for _, t in ipairs(lp.Backpack:GetChildren()) do try(t) end
    if lp.Character then
        for _, t in ipairs(lp.Character:GetChildren()) do try(t) end
    end
    return count
end

task.spawn(function()
    while alive_flag do
        if State.FruitStore then pcall(storeFruits) end
        task.wait(2)
    end
end)

track(workspace.ChildAdded:Connect(function(o)
    if not State.FruitNotify then return end
    task.wait(0.5)
    if o.Parent and isFruit(o) then
        notify("Fruta spawnou", o.Name, 5)
    end
end))

local function fruitNamesOwned()
    local set = {}
    local function scan(container)
        if not container then return end
        for _, t in ipairs(container:GetChildren()) do
            if t:IsA("Tool") and t.Name:find("Fruit") then set[t.Name] = true end
        end
    end
    scan(lp.Backpack)
    scan(lp.Character)
    return set
end

task.spawn(function()
    while alive_flag do
        if State.Gacha then
            local before = fruitNamesOwned()
            pcall(function() CommF:InvokeServer("Cousin", "Buy") end)
            task.wait(1.2)
            local after = fruitNamesOwned()
            for name in pairs(after) do
                if not before[name] then
                    notify("Fruta aleatoria", "Veio: " .. name, 4)
                    if State.GachaWanted ~= "" and name:lower():find(State.GachaWanted:lower(), 1, true) then
                        State.Gacha = false
                        if Ctl.Gacha then pcall(function() Ctl.Gacha:Set(false) end) end
                        notify("Fruta aleatoria", "Conseguiu a fruta desejada: " .. name, 8)
                    elseif State.FruitStore then
                        pcall(storeFruits)
                    end
                end
            end
        end
        task.wait(State.GachaDelay)
    end
end)

----------------------------------------------------------------
-- mar: atacar eventos, barcos
----------------------------------------------------------------
task.spawn(function()
    while alive_flag do
        if seaActive() and not State.Farm and isAlive() then
            pcall(function()
                local r = getHRP()
                local best, bd
                for _, m in ipairs(seaTargets()) do
                    local mr = rootOf(m)
                    if mr and hpOf(m) > 0 and r then
                        local d = (mr.Position - r.Position).Magnitude
                        if not bd or d < bd then best, bd = m, d end
                    end
                end
                if not best then task.wait(1) return end
                local started = tick()
                local function stop() return (not seaActive()) or fruitPending() end
                while seaActive() and isAlive() and best.Parent and hpOf(best) > 0 and (tick() - started) < 60 and alive_flag and not fruitPending() do
                    local mr = rootOf(best)
                    r = getHRP()
                    if not (mr and r) then break end
                    local above = mr.Position + Vector3.new(0, atkHeight(State.SeaHeight), 0)
                    if (r.Position - above).Magnitude > 80 then
                        tweenTo(CFrame.new(above), stop)
                    end
                    r = getHRP()
                    if not r then break end
                    r.CFrame = CFrame.new(above) * CFrame.Angles(math.rad(-90), 0, 0)
                    task.wait()
                end
            end)
        else
            task.wait(0.5)
        end
        task.wait()
    end
end)

local function myBoat()
    local boats = workspace:FindFirstChild("Boats")
    if not boats then return nil end
    for _, b in ipairs(boats:GetChildren()) do
        local owner = b:FindFirstChild("Owner")
        if owner and (owner.Value == lp or tostring(owner.Value) == lp.Name) then return b end
    end
    return nil
end

local function boatSeat(b)
    return b:FindFirstChild("VehicleSeat") or b:FindFirstChildWhichIsA("VehicleSeat", true)
end

local function buyBoat()
    local name = (State.BoatCustom ~= "" and State.BoatCustom) or State.Boat
    local npc = findNPC("boat dealer") or findNPC("boat")
    if npc then
        task.spawn(function()
            tweenTo(npc:GetPivot() * CFrame.new(0, 3, 4))
            if not anyActivity() then setHold(false) end
            local ok = pcall(function() CommF:InvokeServer("BuyBoat", name) end)
            notify("Barco", ok and ("Pedido enviado: " .. name) or "Falhou ao comprar.", 4)
        end)
    else
        local ok = pcall(function() CommF:InvokeServer("BuyBoat", name) end)
        notify("Barco", ok and ("Pedido enviado: " .. name) or "Dealer nao encontrado.", 4)
    end
end

task.spawn(function()
    while alive_flag do
        if (State.AutoSit or State.AutoSail) and isAlive() and not State.Farm then
            pcall(function()
                local b = myBoat()
                local seat = b and boatSeat(b)
                local h = getHum()
                if not (b and seat and h) then task.wait(1) return end
                if not h.Sit then
                    tweenTo(seat.CFrame * CFrame.new(0, 2, 0), function() return not (State.AutoSit or State.AutoSail) end)
                    task.wait(0.5)
                    return
                end
                if State.AutoSail and not seaActive() then
                    local target = seat.CFrame + seat.CFrame.LookVector * 600
                    local tw = TweenService:Create(seat, TweenInfo.new(600 / State.BoatSpeed, Enum.EasingStyle.Linear), { CFrame = target })
                    local done = false
                    local c = tw.Completed:Connect(function() done = true end)
                    tw:Play()
                    while not done and State.AutoSail and not seaActive() and h.Sit and alive_flag do
                        task.wait(0.1)
                    end
                    if not done then tw:Cancel() end
                    c:Disconnect()
                end
            end)
        end
        task.wait(0.5)
    end
end)

----------------------------------------------------------------
-- PvP: auto bounty
----------------------------------------------------------------
local bountySkip = {}

local function bountyCandidate()
    local r = getHRP()
    if not r then return nil end
    local best, bd
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= lp and p.Character and (bountySkip[p] or 0) < tick() and not isFriend(p) then
            local hrp = p.Character:FindFirstChild("HumanoidRootPart")
            local hum = p.Character:FindFirstChildOfClass("Humanoid")
            if hrp and hum and hum.Health > 0 and not p.Character:FindFirstChildOfClass("ForceField") then
                local d = (hrp.Position - r.Position).Magnitude
                if not bd or d < bd then best, bd = p, d end
            end
        end
    end
    return best
end

task.spawn(function()
    while alive_flag do
        if State.BountyOn and isAlive() and not State.Farm then
            pcall(function()
                local p = bountyCandidate()
                if not p then
                    notify("Bounty", "Sem alvos.", 3)
                    task.wait(4)
                    return
                end
                PvPTarget = p
                local started = tick()
                local function stop() return (not State.BountyOn) or (not p.Parent) end
                while State.BountyOn and isAlive() and p.Parent and alive_flag and (tick() - started) < State.BountyMaxTime do
                    local char = p.Character
                    local hrp = char and char:FindFirstChild("HumanoidRootPart")
                    local hum = char and char:FindFirstChildOfClass("Humanoid")
                    if not (hrp and hum) or hum.Health <= 0 then break end
                    local r = getHRP()
                    if not r then break end
                    local above = hrp.Position + Vector3.new(0, atkHeight(State.BountyHeight), 0)
                    if (r.Position - above).Magnitude > 60 then
                        tweenTo(CFrame.new(above), stop)
                    end
                    r = getHRP()
                    if not r then break end
                    r.CFrame = CFrame.new(above) * CFrame.Angles(math.rad(-90), 0, 0)
                    task.wait()
                end
                local hum = p.Character and p.Character:FindFirstChildOfClass("Humanoid")
                if not (hum and hum.Health <= 0) then
                    bountySkip[p] = tick() + 60 -- nao conseguiu matar: pula por 1 minuto
                end
                PvPTarget = nil
            end)
            PvPTarget = nil
        else
            PvPTarget = nil
            task.wait(0.5)
        end
        task.wait()
    end
end)

----------------------------------------------------------------
-- raid
----------------------------------------------------------------
local RaidChips = { "Flame", "Ice", "Quake", "Light", "Dark", "Sand", "Buddha", "Dough", "Shadow", "Venom", "Control", "Soul", "Dragon", "Leopard", "Kitsune", "Magma", "Rumble", "Phoenix", "Spider" }

local function hasChip()
    local function scan(c)
        if not c then return false end
        for _, t in ipairs(c:GetChildren()) do
            if t:IsA("Tool") and t.Name:find("Microchip") then return true end
        end
        return false
    end
    return scan(lp.Backpack) or scan(lp.Character)
end

local function findRaidButton()
    local map = workspace:FindFirstChild("Map")
    if not map then return nil end
    for _, d in ipairs(map:GetDescendants()) do
        if d:IsA("ClickDetector") then
            local p = d.Parent
            local chain, hit = p, false
            for _ = 1, 4 do
                if chain and chain.Name:find("RaidSummon") then hit = true break end
                chain = chain and chain.Parent
            end
            if hit then return d end
        end
    end
    return nil
end

local lastRaidStart, raidIdx, lastEnemySeen = 0, 1, tick()

task.spawn(function()
    while alive_flag do
        if State.RaidOn and isAlive() and (getWorld() == 2 or getWorld() == 3) then
            pcall(function()
                if raidActive() then
                    local e = nearestEnemy(nil)
                    if e then
                        lastEnemySeen = tick()
                        local er = e:FindFirstChild("HumanoidRootPart")
                        local r = getHRP()
                        if er and r then
                            local above = er.Position + Vector3.new(0, atkHeight(State.Height), 0)
                            if (r.Position - above).Magnitude > 60 then
                                tweenTo(CFrame.new(above), function() return not State.RaidOn end)
                            end
                            r = getHRP()
                            if r then r.CFrame = CFrame.new(above) * CFrame.Angles(math.rad(-90), 0, 0) end
                        end
                    else
                        if (tick() - lastEnemySeen) > 4 then
                            raidIdx = math.min(raidIdx + 1, 5)
                            lastEnemySeen = tick()
                        end
                        local loc = raidLocations()
                        local isl = loc and loc:FindFirstChild("Island " .. raidIdx)
                        if isl and isl:IsA("PVInstance") then
                            tweenTo(CFrame.new(isl:GetPivot().Position + Vector3.new(0, 40, 0)), function() return not State.RaidOn end)
                        end
                    end
                else
                    raidIdx = 1
                    if (tick() - lastRaidStart) > 20 then
                        lastRaidStart = tick()
                        if not hasChip() then
                            pcall(function() CommF:InvokeServer("RaidsNpc", "Select", State.RaidChip) end)
                            task.wait(1)
                        end
                        local cd = findRaidButton()
                        if cd and cd.Parent then
                            local part = cd.Parent
                            local pos = part:IsA("BasePart") and part.Position or (part:IsA("PVInstance") and part:GetPivot().Position)
                            if pos then
                                tweenTo(CFrame.new(pos + Vector3.new(0, 4, 0)), function() return not State.RaidOn end)
                                if fireclickdetector then pcall(function() fireclickdetector(cd) end) end
                            end
                        else
                            notify("Raid", "Botao da raid nao encontrado.", 3)
                        end
                    end
                end
            end)
        else
            task.wait(0.5)
        end
        task.wait(0.2)
    end
end)

----------------------------------------------------------------
-- raca (V3 = T, V4 = Y)
----------------------------------------------------------------
task.spawn(function()
    while alive_flag do
        if State.RaceV3 and isAlive() then pressKey(Enum.KeyCode.T) end
        if State.RaceV4 and isAlive() then pressKey(Enum.KeyCode.Y) end
        task.wait(2)
    end
end)

----------------------------------------------------------------
-- loja: legendary swords, TTK
----------------------------------------------------------------
local function ownedItems()
    local owned = {}
    local ok, inv = pcall(function() return CommF:InvokeServer("getInventory") end)
    if ok and type(inv) == "table" then
        for _, it in pairs(inv) do
            if type(it) == "table" and it.Name then owned[it.Name] = true end
        end
    end
    local function scan(c)
        if not c then return end
        for _, t in ipairs(c:GetChildren()) do
            if t:IsA("Tool") then owned[t.Name] = true end
        end
    end
    scan(lp.Backpack)
    scan(lp.Character)
    return owned
end

local LegSwords = { { name = "Shisui", id = "1" }, { name = "Saddi", id = "2" }, { name = "Wando", id = "3" } }

task.spawn(function()
    while alive_flag do
        if State.LegBuy and isAlive() then
            pcall(function()
                if getWorld() ~= 2 then
                    notify("Legendary Sword", "Disponivel so no Sea 2.", 4)
                    State.LegBuy = false
                    if Ctl.Leg then pcall(function() Ctl.Leg:Set(false) end) end
                    return
                end
                local owned = ownedItems()
                local missing = {}
                for _, s in ipairs(LegSwords) do
                    if not owned[s.name] then missing[#missing + 1] = s end
                end
                if #missing == 0 then
                    notify("Legendary Sword", "Voce ja tem Shisui, Saddi e Wando.", 6)
                    State.LegBuy = false
                    if Ctl.Leg then pcall(function() Ctl.Leg:Set(false) end) end
                    return
                end
                local npc = findNPC("legendary")
                if npc then
                    tweenTo(npc:GetPivot() * CFrame.new(0, 3, 4), function() return not State.LegBuy end)
                    for _, s in ipairs(missing) do
                        pcall(function() CommF:InvokeServer("LegendarySwordDealer", s.id) end)
                        task.wait(0.4)
                    end
                    task.wait(2)
                else
                    task.wait(15)
                end
            end)
        end
        task.wait(1)
    end
end)

local function goMysteriousMan()
    local npc = findNPC("mysterious")
    if not npc then
        notify("True Triple Katana", "Mysterious Man nao encontrado. Va ate o Green Zone (Sea 2).", 5)
        return
    end
    task.spawn(function()
        tweenTo(npc:GetPivot() * CFrame.new(0, 3, 4))
        if not anyActivity() then setHold(false) end
        notify("True Triple Katana", "Fale com o Mysterious Man (2M beli, 300 mastery nas 3 espadas).", 6)
    end)
end

local function checkLegendary()
    local owned = ownedItems()
    local parts = {}
    for _, s in ipairs(LegSwords) do
        parts[#parts + 1] = s.name .. ": " .. (owned[s.name] and "tem" or "falta")
    end
    parts[#parts + 1] = "TTK: " .. (owned["True Triple Katana"] and "tem" or "falta")
    notify("Espadas lendarias", table.concat(parts, " | "), 6)
end

----------------------------------------------------------------
-- auto bau e melhor acessorio
----------------------------------------------------------------
local chestIgnore = {}

local function chestCF(c)
    if c:IsA("BasePart") then return c.CFrame end
    if c:IsA("PVInstance") then return c:GetPivot() end
    return nil
end

local function chestList()
    local list = {}
    local ok, tagged = pcall(function() return CollectionService:GetTagged("_ChestTagged") end)
    if ok and type(tagged) == "table" then
        for _, c in ipairs(tagged) do list[#list + 1] = c end
    end
    if #list == 0 then
        local cm = workspace:FindFirstChild("ChestModels")
        if cm then
            for _, c in ipairs(cm:GetChildren()) do list[#list + 1] = c end
        end
    end
    return list
end

local function nearestChest()
    local r = getHRP()
    if not r then return nil end
    local best, bcf, bd
    for _, c in ipairs(chestList()) do
        if c.Parent and not c:GetAttribute("IsDisabled") and (chestIgnore[c] or 0) < tick() then
            local cf = chestCF(c)
            if cf then
                local d = (cf.Position - r.Position).Magnitude
                if not bd or d < bd then best, bcf, bd = c, cf, d end
            end
        end
    end
    return best, bcf
end

local RareNames = { "Fist of Darkness", "God's Chalice" }
local function hasRare()
    local function scan(cont)
        if not cont then return nil end
        for _, t in ipairs(cont:GetChildren()) do
            if t:IsA("Tool") then
                for _, n in ipairs(RareNames) do
                    if t.Name:find(n, 1, true) then return t.Name end
                end
            end
        end
        return nil
    end
    return scan(lp.Backpack) or scan(lp.Character)
end

task.spawn(function()
    local lastChest = tick()
    while alive_flag do
        if State.ChestOn and isAlive() and not State.Farm then
            pcall(function()
                if fruitPending() then task.wait(0.3) return end
                local c, cf = nearestChest()
                if c then
                    lastChest = tick()
                    local function stop() return (not State.ChestOn) or State.Farm or fruitPending() end
                    tweenTo(cf, stop)
                    local r = getHRP()
                    if r and not stop() then
                        local part = c:IsA("BasePart") and c or c:FindFirstChildWhichIsA("BasePart", true)
                        if part and firetouchinterest then
                            pcall(function()
                                firetouchinterest(r, part, 0)
                                firetouchinterest(r, part, 1)
                            end)
                        end
                        task.wait(0.5)
                        chestIgnore[c] = tick() + 30
                    end
                    local rare = hasRare()
                    if rare then
                        State.ChestOn = false
                        if Ctl.Chest then pcall(function() Ctl.Chest:Set(false) end) end
                        notify("Auto Bau", "Item raro: " .. rare, 10)
                        if not anyActivity() then setHold(false) end
                    end
                else
                    if (tick() - lastChest) > 6 then
                        lastChest = tick() + 60
                        notify("Auto Bau", "Sem baus disponiveis neste servidor.", 4)
                    end
                    task.wait(1)
                end
            end)
        else
            task.wait(0.5)
        end
        task.wait()
    end
end)

-- melhor acessorio: raridade primeiro; se voce definir uma lista, a ordem dela manda
local AccDefaultRank = {
    "Valkyrie Helm", "Holy Crown", "Hunter Cape", "Dark Coat", "Ghoul Mask", "Swan Glasses",
    "Black Spikey Coat", "Lei", "Zebra Cap", "Cool Shades", "Blue Spy Coat", "Warrior Helmet",
    "Black Cape", "Pink Coat", "Top Hat", "Pilot Helmet",
}

local function accessoryRank()
    local list = {}
    if State.AccRank ~= "" then
        for name in State.AccRank:gmatch("[^,]+") do
            list[#list + 1] = name:match("^%s*(.-)%s*$")
        end
    end
    for _, n in ipairs(AccDefaultRank) do list[#list + 1] = n end
    return list
end

local function bestAccessory()
    local ok, inv = pcall(function() return CommF:InvokeServer("getInventory") end)
    if not ok or type(inv) ~= "table" then return nil end
    local rank = accessoryRank()
    local userList = State.AccRank ~= ""
    local best, bs
    for _, it in pairs(inv) do
        if type(it) == "table" and it.Type == "Wear" and it.Name then
            local pos = #rank + 1
            for i, n in ipairs(rank) do
                if n:lower() == tostring(it.Name):lower() then pos = i break end
            end
            local rarity = tonumber(it.Rarity) or 0
            local score
            if userList then
                score = (#rank + 1 - pos) * 1000 + rarity
            else
                score = rarity * 1000 + (#rank + 1 - pos)
            end
            if not bs or score > bs then best, bs = it.Name, score end
        end
    end
    return best
end

local lastAcc, lastAccChar = nil, nil
local function equipBestAccessory(force)
    local name = bestAccessory()
    if not name then
        if force then notify("Acessorio", "Nenhum acessorio encontrado no inventario.", 4) end
        return
    end
    -- so equipa se mudou o melhor ou se voce renasceu (evita desequipar por repetir o comando)
    if (not force) and lastAcc == name and lastAccChar == lp.Character then return end
    local c = lp.Character
    if c and c:FindFirstChild(name) then
        lastAcc, lastAccChar = name, lp.Character
        if force then notify("Acessorio", "Ja equipado: " .. name, 4) end
        return
    end
    pcall(function() CommF:InvokeServer("LoadItem", name) end)
    lastAcc, lastAccChar = name, lp.Character
    notify("Acessorio", "Equipando: " .. name, 4)
end

task.spawn(function()
    while alive_flag do
        if State.AccOn and isAlive() then pcall(equipBestAccessory, false) end
        task.wait(20)
    end
end)

----------------------------------------------------------------
-- auto level: farma, troca de quest, vai ao Sea 2 e Sea 3 e para no level maximo
----------------------------------------------------------------
local function myLevel()
    local ok, v = pcall(function() return lp.Data.Level.Value end)
    return (ok and tonumber(v)) or 0
end

local function findEnemyByName(name)
    local folder = getEnemies()
    if not folder then return nil end
    for _, e in ipairs(folder:GetChildren()) do
        local h = e:FindFirstChild("Humanoid")
        local r = e:FindFirstChild("HumanoidRootPart")
        if h and r and h.Health > 0 and (matches(e, name) or e.Name:find(name, 1, true)) then return e end
    end
    return nil
end

local function equipByName(name)
    local h, c = getHum(), lp.Character
    if not (h and c) then return end
    if c:FindFirstChild(name) then return end
    local t = lp.Backpack:FindFirstChild(name)
    if t then h:EquipTool(t) end
end

-- posiciona acima do boss; o motor de ataque bate nele
local function killBoss(boss, stopFn)
    local started = tick()
    while alive_flag and isAlive() and boss.Parent and (not stopFn()) and (tick() - started) < 120 do
        local h = boss:FindFirstChild("Humanoid")
        local br = boss:FindFirstChild("HumanoidRootPart")
        if not (h and br) or h.Health <= 0 then break end
        local r = getHRP()
        if not r then break end
        local above = br.Position + Vector3.new(0, atkHeight(State.Height), 0)
        if (r.Position - above).Magnitude > 60 then tweenTo(CFrame.new(above), stopFn) end
        r = getHRP()
        if not r then break end
        r.CFrame = CFrame.new(above) * CFrame.Angles(math.rad(-90), 0, 0)
        task.wait()
    end
end

-- guarda o estado para retomar o Auto Level depois da troca de mar
local function markResume()
    getgenv().HubResume = { AutoLevel = true, MaxLevel = State.MaxLevel, AutoSea = State.AutoSea }
end

local function levelStop()
    return not (State.AutoLevel and State.AutoSea)
end

-- Sea 1 -> Sea 2 (nivel 700): Key do Detective, porta de gelo, Ice Admiral
local function secondSea()
    local map = workspace:FindFirstChild("Map")
    local ice = map and map:FindFirstChild("Ice")
    local door = ice and ice:FindFirstChild("Door")
    local doorPos = CFrame.new(1347.7124, 37.3751602, -1325.6488)

    local boss = findEnemyByName("Ice Admiral")
    if boss then
        killBoss(boss, levelStop)
        markResume()
        queueReload()
        pcall(function() CommF:InvokeServer("TravelDressrosa") end)
        task.wait(3)
        return
    end
    if door and door.CanCollide == true and door.Transparency == 0 then
        pcall(function() CommF:InvokeServer("DressrosaQuestProgress", "Detective") end)
        task.wait(0.5)
        equipByName("Key")
        tweenTo(doorPos, levelStop)
        task.wait(1)
        return
    end
    -- porta aberta e boss ainda nao apareceu: espera perto dele e tenta viajar
    tweenTo(CFrame.new(1266.08948, 40, -1399.57678), levelStop)
    task.wait(3)
    markResume()
    queueReload()
    pcall(function() CommF:InvokeServer("TravelDressrosa") end)
    task.wait(3)
end

-- Sea 2 -> Sea 3 (nivel 1500): Don Swan, rip_indra e TravelZou
local function thirdSea()
    local ok, c = pcall(function() return CommF:InvokeServer("ZQuestProgress", "Check") end)
    if not ok then c = nil end
    if c == 1 then
        markResume()
        queueReload()
        pcall(function() CommF:InvokeServer("TravelZou") end)
        task.wait(3)
    elseif c == 0 then
        local v = findEnemyByName("rip_indra")
        if v then
            killBoss(v, levelStop)
            markResume()
            queueReload()
            pcall(function() CommF:InvokeServer("TravelZou") end)
            task.wait(3)
        else
            pcall(function() CommF:InvokeServer("ZQuestProgress", "Check") end)
            task.wait(0.1)
            pcall(function() CommF:InvokeServer("ZQuestProgress", "Begin") end)
            task.wait(2)
        end
    else
        local v = findEnemyByName("Don Swan")
        if v then
            killBoss(v, levelStop)
        else
            tweenTo(CFrame.new(2293.7, 12.5, 663.1), levelStop)
            task.wait(2)
        end
    end
end

task.spawn(function()
    while alive_flag do
        if State.AutoLevel and isAlive() then
            pcall(function()
                local lvl = myLevel()
                if lvl >= State.MaxLevel then
                    State.AutoLevel = false
                    State.Farm = false
                    Travel.active = false
                    Moving = false
                    if Ctl.AutoLevel then pcall(function() Ctl.AutoLevel:Set(false) end) end
                    notify("Auto Level", "Level " .. lvl .. " atingido. Parei.", 10)
                elseif State.AutoSea and getWorld() == 1 and lvl >= 700 then
                    Travel.active = true
                    pcall(secondSea)
                    Travel.active = false
                elseif State.AutoSea and getWorld() == 2 and lvl >= 1500 then
                    Travel.active = true
                    pcall(thirdSea)
                    Travel.active = false
                else
                    State.FarmMode = "Por nivel"
                    State.Quest = true
                    State.Farm = true
                end
            end)
        end
        task.wait(1)
    end
end)

----------------------------------------------------------------
-- ESP (marcadores no mundo sobre frutas e players)
----------------------------------------------------------------
do
local tags = {}

local function makeTag(adornee, color)
    local bb = Instance.new("BillboardGui")
    bb.Adornee = adornee
    bb.Size = UDim2.fromOffset(180, 34)
    bb.StudsOffset = Vector3.new(0, 3, 0)
    bb.AlwaysOnTop = true
    local tl = Instance.new("TextLabel")
    tl.Size = UDim2.fromScale(1, 1)
    tl.BackgroundTransparency = 1
    tl.TextColor3 = color
    tl.TextStrokeTransparency = 0
    tl.Font = Enum.Font.GothamBold
    tl.TextSize = 14
    tl.Parent = bb
    bb.Parent = espFolder
    return bb, tl
end

local function clearTags(kind)
    for k, v in pairs(tags) do
        if v.kind == kind then
            v.gui:Destroy()
            tags[k] = nil
        end
    end
end

task.spawn(function()
    while alive_flag do
        local r = getHRP()
        if State.FruitESP then
            for _, o in ipairs(workspace:GetChildren()) do
                if isFruit(o) then
                    local t = tags[o]
                    if not t then
                        local gui, lbl = makeTag(o.Handle, Color3.fromRGB(255, 120, 200))
                        t = { gui = gui, lbl = lbl, kind = "fruit" }
                        tags[o] = t
                    end
                    local d = r and math.floor((o.Handle.Position - r.Position).Magnitude) or 0
                    t.lbl.Text = o.Name .. "\n[" .. d .. "m]"
                end
            end
        else
            clearTags("fruit")
        end
        if State.PlayerESP then
            for _, p in ipairs(Players:GetPlayers()) do
                if p ~= lp and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                    local t = tags[p]
                    if not t then
                        local gui, lbl = makeTag(p.Character.HumanoidRootPart, Color3.fromRGB(120, 200, 255))
                        t = { gui = gui, lbl = lbl, kind = "player" }
                        tags[p] = t
                    end
                    if t.gui.Adornee ~= p.Character.HumanoidRootPart then
                        t.gui.Adornee = p.Character.HumanoidRootPart
                    end
                    local h = p.Character:FindFirstChildOfClass("Humanoid")
                    local d = r and math.floor((p.Character.HumanoidRootPart.Position - r.Position).Magnitude) or 0
                    t.lbl.Text = p.DisplayName .. "\n" .. (h and math.floor(h.Health) or 0) .. " hp [" .. d .. "m]"
                end
            end
        else
            clearTags("player")
        end
        for k, v in pairs(tags) do
            if typeof(k) == "Instance" and k.Parent == nil then
                v.gui:Destroy()
                tags[k] = nil
            end
        end
        task.wait(0.4)
    end
end)
end

----------------------------------------------------------------
-- stats, player
----------------------------------------------------------------
local statOrder = { "Melee", "Defense", "Sword", "Gun", "Blox Fruit" }
local statMap = { ["Melee"] = "Melee", ["Defense"] = "Defense", ["Sword"] = "Sword", ["Gun"] = "Gun", ["Blox Fruit"] = "Demon Fruit" }

local function selectedStats()
    local list = {}
    for _, n in ipairs(statOrder) do
        if State.StatSel[n] then list[#list + 1] = n end
    end
    return list
end

-- divide os pontos igualmente entre os stats marcados
local function distributePoints(maxPerRound)
    local sel = selectedStats()
    if #sel == 0 then return end
    local pts = lp.Data.Points.Value
    if pts <= 0 then return end
    local budget = math.min(pts, maxPerRound or pts)
    local each = math.floor(budget / #sel)
    local extra = budget - each * #sel
    for i, n in ipairs(sel) do
        local amount = each + ((i == 1) and extra or 0)
        if amount > 0 then
            pcall(function() CommF:InvokeServer("AddPoint", statMap[n], amount) end)
        end
    end
end

task.spawn(function()
    while alive_flag do
        if State.AutoStats then pcall(distributePoints, State.StatAmount) end
        task.wait(1)
    end
end)

local function refundStats()
    local m = State.ResetMethod
    if m == "Fragmentos" then
        pcall(function() CommF:InvokeServer("BlackbeardReward", "Refund", "1") end)
        task.wait(0.3)
        pcall(function() CommF:InvokeServer("BlackbeardReward", "Refund", "2") end)
    elseif m == "Ossos" then
        pcall(function() CommF:InvokeServer("Bones", "Buy", 1, 2) end)
    else
        pcall(function() CommF:InvokeServer("Candies", "Check") end)
        pcall(function() CommF:InvokeServer("Candies", "Buy", 1, 2) end)
    end
end

local function resetAndDistribute()
    refundStats()
    task.wait(1.5)
    pcall(distributePoints, nil)
end

-- rolar raca
local RaceNames = { "Human", "Skypiea", "Fishman", "Mink", "Ghoul", "Cyborg", "Draco" }

local function currentRace()
    local ok, v = pcall(function() return lp.Data.Race.Value end)
    return (ok and v ~= nil) and tostring(v) or nil
end

local function rerollRace()
    local m = State.RaceMethod
    if m == "Fragmentos" then
        pcall(function() CommF:InvokeServer("BlackbeardReward", "Reroll", "1") end)
        task.wait(0.3)
        pcall(function() CommF:InvokeServer("BlackbeardReward", "Reroll", "2") end)
    elseif m == "Ossos" then
        pcall(function() CommF:InvokeServer("Bones", "Buy", 1, 3) end)
    else
        pcall(function() CommF:InvokeServer("Candies", "Check") end)
        pcall(function() CommF:InvokeServer("Candies", "Buy", 1, 3) end)
    end
end

task.spawn(function()
    while alive_flag do
        if State.RaceRoll then
            pcall(function()
                local any = false
                for _, n in ipairs(RaceNames) do
                    if State.RaceWant[n] then any = true end
                end
                local cur = currentRace()
                if not any then
                    State.RaceRoll = false
                    if Ctl.Race then pcall(function() Ctl.Race:Set(false) end) end
                    notify("Rolar raca", "Marque ao menos uma raca desejada.", 4)
                elseif cur and State.RaceWant[cur] then
                    State.RaceRoll = false
                    if Ctl.Race then pcall(function() Ctl.Race:Set(false) end) end
                    notify("Rolar raca", "Conseguiu: " .. cur, 10)
                else
                    rerollRace()
                end
            end)
        end
        task.wait(State.RaceDelay)
    end
end)

-- rerrol de ossos (Random Surprise)
task.spawn(function()
    while alive_flag do
        if State.BoneRoll then
            pcall(function()
                local before = fruitNamesOwned()
                CommF:InvokeServer("Bones", "Buy", 1, 1)
                task.wait(0.4)
                local after = fruitNamesOwned()
                for name in pairs(after) do
                    if not before[name] then notify("Ossos", "Veio: " .. name, 4) end
                end
                if State.FruitStore then storeFruits() end
            end)
        end
        task.wait(State.BoneDelay)
    end
end)

-- Soul Guitar (parcial: pantano e fantasma; os outros passos sao manuais)
do
local function guitarProgress()
    local ok, res = pcall(function() return CommF:InvokeServer("GuitarPuzzleProgress", "Check") end)
    return ok and res or nil
end

local function describeGuitar(p)
    if type(p) ~= "table" then return "quest ainda nao iniciada" end
    local parts = {}
    for _, k in ipairs({ "Swamp", "Gravestones", "Ghost", "Trophies", "Pipes" }) do
        if p[k] ~= nil then parts[#parts + 1] = k .. ": " .. (p[k] and "ok" or "falta") end
    end
    if #parts == 0 then return "sem dados" end
    return table.concat(parts, " | ")
end

local lastGuitarNote = 0
task.spawn(function()
    while alive_flag do
        if State.SoulGuitar and isAlive() and getWorld() == 3 and not State.Farm and not State.AutoLevel then
            pcall(function()
                local function stop() return not State.SoulGuitar end
                local p = guitarProgress()
                if type(p) ~= "table" then
                    Travel.active = true
                    tweenTo(CFrame.new(-8655.0166, 141.3167, 6160.0224), stop)
                    pcall(function() CommF:InvokeServer("gravestoneEvent", 2, true) end)
                    task.wait(2)
                    Travel.active = false
                elseif p.Swamp == false then
                    local z = findEnemyByName("Living Zombie")
                    Travel.active = true
                    if z then
                        killBoss(z, stop)
                    else
                        local sp = spawnPos("Living Zombie")
                        if sp then tweenTo(CFrame.new(sp + Vector3.new(0, 30, 0)), stop) end
                        task.wait(1)
                    end
                    Travel.active = false
                elseif p.Ghost == false and findNPC("ghost") then
                    pcall(function() CommF:InvokeServer("GuitarPuzzleProgress", "Ghost") end)
                    task.wait(0.3)
                    pcall(function() CommF:InvokeServer("GuitarPuzzleProgress", "Ghost", true) end)
                    task.wait(2)
                elseif (tick() - lastGuitarNote) > 20 then
                    lastGuitarNote = tick()
                    notify("Soul Guitar", "Proximo passo e manual. " .. describeGuitar(p), 8)
                end
            end)
        end
        task.wait(1)
    end
end)

end

track(RunService.Heartbeat:Connect(function()
    if State.Speed then
        local h = getHum()
        if h then h.WalkSpeed = State.SpeedValue end
    end
end))

track(UIS.JumpRequest:Connect(function()
    if State.InfJump then
        local h = getHum()
        if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end))

track(lp.Idled:Connect(function()
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end))

----------------------------------------------------------------
-- teleport
----------------------------------------------------------------
local function V(x, y, z) return CFrame.new(x, y, z) end
local Places = {}
local function addPlaces(prefix, list)
    for k, v in pairs(list) do Places[prefix .. k] = v end
end
do
    addPlaces("Sea 1 - ", {
        ["Middle Town"] = V(-1193.9, 12, -549.8), ["Pirate Starter"] = V(1038, 15, 1550),
        ["Marine Starter"] = V(-2674.5, 32.1, 2187.0), ["Jungle"] = V(-1866.3, 29.9, 21.6),
        ["Buggy Island"] = V(-981.0, 30.4, 3966.8), ["Desert Island"] = V(999.9, 7.6, 4490.3),
        ["Snow Island"] = V(1519.5, 78.0, -1510.9), ["Marineford"] = V(-4763.7, 13.4, 4288.8),
        ["Sky Islands"] = V(-4973.7, 280.7, -1119.4), ["Mob Island (Saber)"] = V(-1527.2, 34.1, -33.2),
        ["Impel Down"] = V(5278.6, 7.1, 391.6), ["Colosseum"] = V(-1973.1, 9.0, -2744.9),
        ["Volcano"] = V(-5623.8, 17.0, 8314.1), ["Fishman Island"] = V(3894.3, 4.0, -1915.2),
        ["Upper Sky Islands"] = V(-6040.2, 5468.0, 1734.2), ["Water 7"] = V(5430.4, 78.0, 3953.6),
        ["Boss: Chef"] = V(-1120.5, 54.7, 4121.2), ["Boss: Yeti"] = V(1181.7, 104.0, -1616.9),
        ["Boss: Mob Boss"] = V(-2880.7, 6.7, 5430.9), ["Boss: Saber Expert"] = V(-1527.2, 34.1, -33.2),
        ["Boss: Warden"] = V(5623.2, 1.4, 733.8), ["Boss: Magma General"] = V(-5625.7, 55.4, 8623.0),
        ["Boss: Sky Warlord"] = V(-6271.6, 5472.8, 1887.8), ["Boss: Cyborg"] = V(6252.4, 9.3, 4941.4),
        ["Boss: Ice Admiral"] = V(1212.4, 20.4, -1429.6),
    })
end
do
    addPlaces("Sea 2 - ", {
        ["Kingdom of Rose"] = V(-195.1, 155.3, 279.9), ["Cafe"] = V(-380.4, 72.8, 303.2),
        ["Mansion"] = V(-393.3, 367.3, 687.5), ["Colosseum"] = V(-1836.4, 72.8, 1360.2),
        ["Swan's Room"] = V(2293.7, 12.5, 663.1), ["Factory"] = V(431.0, 238.4, -433.2),
        ["Green Zone"] = V(-2340.8, 155.3, -3396.3), ["Dark Arena"] = V(3807.1, 11.8, -3452.2),
        ["Graveyard Island"] = V(-5577.9, 87.6, -782.2), ["Snow Mountain"] = V(856.2, 50.3, -5278.3),
        ["Hot and Cold"] = V(-5734.3, 49.4, -5146.4), ["Cursed Ship"] = V(900.9, 144.0, 33072.6),
        ["Ice Castle"] = V(6062.3, 155.3, -6880.9), ["Forgotten Island"] = V(-3194.2, 155.3, -10795.3),
        ["Boss: Diamond"] = V(-1711.4, 206.0, -97.1), ["Boss: Jeremy"] = V(2338.0, 451.4, 700.1),
        ["Boss: Smoke Admiral"] = V(-4857.4, 233.7, -5583.2), ["Boss: Awakened Ice Admiral"] = V(6551.8, 325.3, -6989.9),
    })
end
do
    addPlaces("Sea 3 - ", {
        ["Port Town"] = V(-610.4, 57.8, 6436.3), ["Dragon Dojo"] = V(5704.4, 1168.1, 937.0),
        ["Castle on the Sea"] = V(-5436.6, 815.6, -2701.7), ["Floating Turtle"] = V(-12164.6, -548.9, -8454.9),
        ["Friendly Arena"] = V(5012.8, 72.8, -1570.6), ["Great Tree"] = V(3036.3, 815.6, -7149.9),
        ["Haunted Castle"] = V(-9530.6, -132.9, 5763.1), ["Beautiful Pirate Domain"] = V(5366.6, 71.2, -225.9),
        ["Mansion"] = V(-12547.7, 290.1, -7487.1), ["North Pole"] = V(-1141.1, 57.8, -14480.7),
        ["Sea of Treats"] = V(-1505.3, 57.8, -10724.1), ["Secret Temple"] = V(5226.2, 63.5, 858.8),
        ["Tiki Outpost"] = V(-16641.5, 213.3, 435.4), ["Heavenly Dimension"] = V(-22709.6, 5259.0, 3886.6),
        ["Hell Dimension"] = V(-22737.6, 5120.0, 2234.6),
        ["Boss: Kilo Admiral"] = V(2998.3, 508.8, -7344.3), ["Boss: Captain Elephant"] = V(-13365.5, 321.2, -8485.0),
        ["Boss: Longma"] = V(-10156.2, 337.8, -9445.9), ["Boss: Cake Queen"] = V(-678.5, 381.9, -11114.3),
        ["Boss: Cake Prince"] = V(-2089.9, 4536.9, -14800.0),
    })
end

local function placeNames()
    local t = {}
    for k in pairs(Places) do t[#t + 1] = k end
    table.sort(t)
    if #t == 0 then t[1] = "Sem locais neste sea" end
    return t
end

local function travelSea(n)
    if n == getWorld() then
        notify("Sea", "Voce ja esta no Sea " .. n, 3)
        return
    end
    queueReload()
    task.spawn(function()
        if n == 2 and getWorld() == 1 then
            -- o Experienced Captain fica perto desta posicao
            tweenTo(CFrame.new(-1130.2, 13.2, 1714.9))
            if not anyActivity() then setHold(false) end
            pcall(function() CommF:InvokeServer("TravelDressrosa") end)
        elseif n == 2 then
            pcall(function() CommF:InvokeServer("TravelDressrosa") end)
        elseif n == 3 then
            pcall(function() CommF:InvokeServer("TravelZou") end)
        else
            pcall(function() CommF:InvokeServer("TravelMain") end)
        end
        notify("Sea", "Pedido enviado para o Sea " .. n .. " (precisa do nivel minimo).", 4)
    end)
end

local SwordList = { "Cutlass", "Katana", "Iron Mace", "Duel Katana", "Triple Katana", "Pipe", "Dual-Headed Blade", "Bisento", "Soul Cane" }
local GunList = { "Slingshot", "Flintlock", "Musket", "Refined Slingshot", "Dual Flintlock", "Cannon", "Bazooka", "Acidum Rifle" }
local buyChoice = { Sword = SwordList[1], Gun = GunList[1] }
local function buyItem(name)
    local ok = pcall(function() CommF:InvokeServer("BuyItem", name) end)
    notify("Loja", (ok and "Pedido enviado: " or "Falhou: ") .. name, 3)
end

----------------------------------------------------------------
-- INTERFACE: WindUI original (API nativa, sem adaptadores)
----------------------------------------------------------------
local function buildUI()
local function safeTab(name, fn)
    local ok, err = xpcall(fn, debug.traceback)
    if not ok then warn("[Hub] erro na aba " .. name .. ": " .. tostring(err)) end
end
local ThemeNames = { "Dark", "Light", "Rose", "Plant", "Red", "Indigo", "Sky", "Violet", "Amber", "Emerald" }

-- o Dropdown da WindUI pode devolver string ou tabela; isto so extrai o texto
local function optVal(v)
    if type(v) == "table" then return v.Title or v.Name or v[1] end
    return v
end

-- atalhos que chamam diretamente os componentes da WindUI
local function tg(tab, title, key, desc)
    return tab:Toggle({
        Title = title, Desc = desc, Default = State[key], Value = State[key],
        Callback = function(v) State[key] = v end,
    })
end
local function sl(tab, title, min, max, step, default, cb)
    return tab:Slider({
        Title = title, Step = step,
        Value = { Min = min, Max = max, Default = default },
        Callback = cb,
    })
end
local function dd(tab, title, values, key)
    return tab:Dropdown({
        Title = title, Values = values, Value = State[key],
        Callback = function(v) State[key] = optVal(v) end,
    })
end

-- Farm
safeTab("Farm", function()
local tFarm = Window:Tab({ Title = "Farm", Icon = "sword" })
tFarm:Section({ Title = "Auto Level" })
Ctl.AutoLevel = tFarm:Toggle({
    Title = "Auto Level", Desc = "Farma, troca de mar e para no level maximo",
    Default = State.AutoLevel, Value = State.AutoLevel, Callback = function(v) State.AutoLevel = v end,
})
tg(tFarm, "Trocar de mar sozinho", "AutoSea")
Ctl.MaxLevel = tFarm:Input({
    Title = "Level maximo", Value = tostring(State.MaxLevel), Placeholder = "2800",
    Callback = function(t)
        local n = tonumber(t)
        if n then State.MaxLevel = math.floor(n) end
    end,
})
tFarm:Section({ Title = "Farm manual" })
tg(tFarm, "Auto Farm", "Farm")
dd(tFarm, "Modo", { "Por nivel", "Mob manual", "Bones" }, "FarmMode")
State.SelectedMob = State.SelectedMob or mobNames()[1]
dd(tFarm, "Mob", mobNames(), "SelectedMob")
tFarm:Input({
    Title = "Mob personalizado", Value = State.CustomMob, Placeholder = "Nome exato do mob",
    Callback = function(t) State.CustomMob = tostring(t) end,
})
tg(tFarm, "Pegar quest", "Quest")
tg(tFarm, "Puxar mobs", "Bring")
tg(tFarm, "Haki automatico", "Haki")
sl(tFarm, "Velocidade do tween", 50, 400, 10, State.TweenSpeed, function(v) State.TweenSpeed = tonumber(v) or v end)
sl(tFarm, "Altura do ataque", 5, 60, 1, State.Height, function(v) State.Height = tonumber(v) or v end)

end)

-- Combate
safeTab("Combate", function()
local tCombat = Window:Tab({ Title = "Combate", Icon = "swords" })
tCombat:Section({ Title = "Arma" })
dd(tCombat, "Arma", { "Melee", "Sword", "Gun", "Blox Fruit" }, "Weapon")
tCombat:Input({
    Title = "Nome da arma (opcional)", Value = State.WeaponName, Placeholder = "Vazio = usar o tipo",
    Callback = function(t) State.WeaponName = tostring(t) end,
})
tCombat:Section({ Title = "Ataque" })
tg(tCombat, "Fast attack", "FastAttack")
dd(tCombat, "Metodo", { "Automatico", "Somente clique" }, "AttackMethod")
sl(tCombat, "Intervalo (s)", 0.05, 0.5, 0.05, State.AttackDelay, function(v) State.AttackDelay = tonumber(v) or v end)
sl(tCombat, "Alcance", 20, 150, 5, State.AttackRange, function(v) State.AttackRange = tonumber(v) or v end)
tCombat:Section({ Title = "Alvos" })
tg(tCombat, "Atacar mobs", "HitMobs")
tg(tCombat, "Atacar players", "HitPlayers")
tg(tCombat, "Ignorar amigos", "IgnoreFriends")
tCombat:Section({ Title = "Skills" })
tg(tCombat, "Usar skills", "UseSkills")
sl(tCombat, "Intervalo das skills (s)", 0.2, 3, 0.1, State.SkillDelay, function(v) State.SkillDelay = tonumber(v) or v end)
for _, k in ipairs({ "Z", "X", "C", "V", "F" }) do
    tCombat:Toggle({ Title = "Skill " .. k, Default = State.Skill[k], Value = State.Skill[k], Callback = function(v) State.Skill[k] = v end })
end

end)

-- Frutas
safeTab("Frutas", function()
local tFruit = Window:Tab({ Title = "Frutas", Icon = "apple" })
tFruit:Section({ Title = "Frutas no mapa" })
tg(tFruit, "ESP de frutas", "FruitESP")
tg(tFruit, "Coletar frutas", "FruitCollect")
tg(tFruit, "Puxar fruta ate voce", "FruitBring")
tg(tFruit, "Guardar frutas", "FruitStore")
tg(tFruit, "Avisar quando spawnar", "FruitNotify")
tFruit:Section({ Title = "Fruta aleatoria" })
Ctl.Gacha = tFruit:Toggle({
    Title = "Comprar fruta aleatoria", Default = State.Gacha, Value = State.Gacha,
    Callback = function(v) State.Gacha = v end,
})
sl(tFruit, "Intervalo (s)", 1, 10, 0.5, State.GachaDelay, function(v) State.GachaDelay = tonumber(v) or v end)
tFruit:Input({
    Title = "Fruta desejada (para ao conseguir)", Value = State.GachaWanted, Placeholder = "Ex.: Leopard",
    Callback = function(t) State.GachaWanted = tostring(t) end,
})

end)

-- Stats
safeTab("Stats", function()
local tStats = Window:Tab({ Title = "Stats", Icon = "bar-chart" })
tStats:Section({ Title = "Pontos" })
tg(tStats, "Auto stats", "AutoStats")
sl(tStats, "Pontos por rodada", 1, 100, 1, State.StatAmount, function(v) State.StatAmount = tonumber(v) or v end)
for _, n in ipairs(statOrder) do
    tStats:Toggle({ Title = n, Default = State.StatSel[n], Value = State.StatSel[n], Callback = function(v) State.StatSel[n] = v end })
end
tStats:Section({ Title = "Resetar stats" })
dd(tStats, "Metodo", { "Fragmentos", "Ossos", "Doces" }, "ResetMethod")
tStats:Button({ Title = "Resetar e redistribuir", Callback = function() task.spawn(resetAndDistribute) end })

end)

-- Player
safeTab("Player", function()
local tPlayer = Window:Tab({ Title = "Player", Icon = "user" })
tPlayer:Section({ Title = "Movimento" })
tg(tPlayer, "Velocidade", "Speed")
sl(tPlayer, "Valor da velocidade", 16, 200, 2, State.SpeedValue, function(v) State.SpeedValue = tonumber(v) or v end)
tg(tPlayer, "Pulo infinito", "InfJump")
tg(tPlayer, "Noclip", "Noclip")
tPlayer:Section({ Title = "Visual" })
tg(tPlayer, "ESP de players", "PlayerESP")

end)

-- PvP
safeTab("PvP", function()
local tPvp = Window:Tab({ Title = "PvP", Icon = "skull" })
tPvp:Section({ Title = "Auto bounty" })
tg(tPvp, "Auto bounty", "BountyOn")
sl(tPvp, "Altura sobre o alvo", 5, 40, 1, State.BountyHeight, function(v) State.BountyHeight = tonumber(v) or v end)
sl(tPvp, "Tempo maximo por alvo (s)", 5, 60, 1, State.BountyMaxTime, function(v) State.BountyMaxTime = tonumber(v) or v end)
tPvp:Section({ Title = "Aura" })
tg(tPvp, "Aura de ataque", "Aura")

end)

-- Raid
safeTab("Raid", function()
local tRaid = Window:Tab({ Title = "Raid", Icon = "zap" })
tRaid:Section({ Title = "Auto raid (Sea 2 e 3)" })
tg(tRaid, "Auto raid", "RaidOn")
dd(tRaid, "Chip", RaidChips, "RaidChip")

end)

-- Raca
safeTab("Raca", function()
local tRace = Window:Tab({ Title = "Raca", Icon = "dna" })
tRace:Section({ Title = "Habilidades" })
tg(tRace, "Auto V3 (T)", "RaceV3")
tg(tRace, "Auto V4 (Y)", "RaceV4")
tRace:Section({ Title = "Rolar raca" })
Ctl.Race = tRace:Toggle({
    Title = "Rolar ate conseguir", Default = State.RaceRoll, Value = State.RaceRoll,
    Callback = function(v) State.RaceRoll = v end,
})
dd(tRace, "Metodo", { "Fragmentos", "Ossos", "Doces" }, "RaceMethod")
sl(tRace, "Intervalo (s)", 1, 10, 0.5, State.RaceDelay, function(v) State.RaceDelay = tonumber(v) or v end)
for _, n in ipairs(RaceNames) do
    tRace:Toggle({ Title = "Quero: " .. n, Default = State.RaceWant[n], Value = State.RaceWant[n], Callback = function(v) State.RaceWant[n] = v end })
end
tRace:Section({ Title = "Ossos" })
tg(tRace, "Rolar ossos (Random Surprise)", "BoneRoll")
sl(tRace, "Intervalo dos ossos (s)", 0.3, 5, 0.1, State.BoneDelay, function(v) State.BoneDelay = tonumber(v) or v end)
tRace:Section({ Title = "Soul Guitar" })
Ctl.Soul = tRace:Toggle({
    Title = "Soul Guitar (parcial)", Desc = "Sea 3; os outros passos sao manuais",
    Default = State.SoulGuitar, Value = State.SoulGuitar, Callback = function(v) State.SoulGuitar = v end,
})

end)

-- Mar
safeTab("Mar", function()
local tSea = Window:Tab({ Title = "Mar", Icon = "waves" })
tSea:Section({ Title = "Eventos" })
tg(tSea, "Leviathan", "SeaLeviathan")
tg(tSea, "Sea Beast", "SeaBeast")
tg(tSea, "Mobs do mar", "SeaMobs")
sl(tSea, "Altura sobre o alvo", 10, 80, 1, State.SeaHeight, function(v) State.SeaHeight = tonumber(v) or v end)
tSea:Section({ Title = "Barco" })
dd(tSea, "Barco", { "PirateBrigade", "PirateSloop", "MarineBrigade", "MarineGrandBrigade", "Beast Hunter" }, "Boat")
tSea:Input({
    Title = "Barco personalizado", Value = State.BoatCustom, Placeholder = "Nome exato",
    Callback = function(t) State.BoatCustom = tostring(t) end,
})
tSea:Button({ Title = "Comprar barco", Callback = buyBoat })
tg(tSea, "Sentar no barco", "AutoSit")
tg(tSea, "Navegar sozinho", "AutoSail")
sl(tSea, "Velocidade do barco", 50, 400, 10, State.BoatSpeed, function(v) State.BoatSpeed = tonumber(v) or v end)

end)

-- Loja
safeTab("Loja", function()
local tShop = Window:Tab({ Title = "Loja", Icon = "shopping-cart" })
tShop:Section({ Title = "Espadas lendarias" })
Ctl.Leg = tShop:Toggle({
    Title = "Comprar Shisui, Saddi e Wando", Desc = "Sea 2", Default = State.LegBuy, Value = State.LegBuy,
    Callback = function(v) State.LegBuy = v end,
})
tShop:Button({ Title = "Ver quais eu tenho", Callback = function() task.spawn(checkLegendary) end })
tShop:Button({ Title = "Ir ate o Mysterious Man (TTK)", Callback = goMysteriousMan })
tShop:Section({ Title = "Espadas e armas" })
tShop:Dropdown({
    Title = "Espada", Values = SwordList, Value = buyChoice.Sword,
    Callback = function(v) buyChoice.Sword = optVal(v) end,
})
tShop:Button({ Title = "Comprar espada", Callback = function() buyItem(buyChoice.Sword) end })
tShop:Dropdown({
    Title = "Arma de fogo", Values = GunList, Value = buyChoice.Gun,
    Callback = function(v) buyChoice.Gun = optVal(v) end,
})
tShop:Button({ Title = "Comprar arma", Callback = function() buyItem(buyChoice.Gun) end })

end)

-- Itens
safeTab("Itens", function()
local tItems = Window:Tab({ Title = "Itens", Icon = "package" })
tItems:Section({ Title = "Baus" })
Ctl.Chest = tItems:Toggle({
    Title = "Auto bau", Desc = "Para ao achar item raro", Default = State.ChestOn, Value = State.ChestOn,
    Callback = function(v) State.ChestOn = v end,
})
tItems:Section({ Title = "Acessorio" })
tg(tItems, "Equipar melhor acessorio", "AccOn")
tItems:Input({
    Title = "Ordem de acessorios (virgula)", Value = State.AccRank, Placeholder = "Ex.: Valkyrie Helm, Holy Crown",
    Callback = function(t) State.AccRank = tostring(t) end,
})
tItems:Button({ Title = "Equipar agora", Callback = function() task.spawn(equipBestAccessory, true) end })

end)

-- Teleport
safeTab("Teleport", function()
local tTp = Window:Tab({ Title = "Teleport", Icon = "map-pin" })
local tpChoice = placeNames()[1]
tTp:Section({ Title = "Locais" })
tTp:Dropdown({
    Title = "Local", Values = placeNames(), Value = tpChoice,
    Callback = function(v) tpChoice = optVal(v) end,
})
tTp:Button({ Title = "Ir ate o local", Callback = function()
    local cf = Places[tpChoice]
    if not cf then notify("Teleport", "Local invalido.", 3) return end
    task.spawn(function()
        tweenTo(cf)
        if not anyActivity() then setHold(false) end
    end)
end })
tTp:Section({ Title = "Mares" })
tTp:Button({ Title = "Ir para o Sea 1", Callback = function() travelSea(1) end })
tTp:Button({ Title = "Ir para o Sea 2", Callback = function() travelSea(2) end })
tTp:Button({ Title = "Ir para o Sea 3", Callback = function() travelSea(3) end })

end)

-- Config
safeTab("Config", function()
local tCfg = Window:Tab({ Title = "Config", Icon = "settings" })
tCfg:Section({ Title = "Tema" })
tCfg:Dropdown({
    Title = "Tema", Values = ThemeNames, Value = "Dark",
    Callback = function(v) pcall(function() WindUI:SetTheme(optVal(v)) end) end,
})
tCfg:Section({ Title = "Script" })
tCfg:Button({ Title = "Descarregar script", Callback = function()
    if getgenv().HubUnload then getgenv().HubUnload() end
end })
end)
print("[Hub] interface pronta")
end

local okUI, errUI = xpcall(buildUI, debug.traceback)
if not okUI then
    warn("[Hub] erro ao montar a interface: " .. tostring(errUI))
end

----------------------------------------------------------------
-- descarregar
----------------------------------------------------------------
local function unload()
    alive_flag = false
    for k, v in pairs(State) do
        if type(v) == "boolean" then State[k] = false end
    end
    Travel.active = false
    Moving = false
    for _, c in ipairs(conns) do
        pcall(function() c:Disconnect() end)
    end
    conns = {}
    pcall(setHold, false)
    pcall(function() espFolder:Destroy() end)
    pcall(function() if Window then Window:Destroy() end end)
    if getgenv().HubUnload == unload then getgenv().HubUnload = nil end
end
getgenv().HubUnload = unload

-- retoma o Auto Level depois da troca de mar
local resume = getgenv().HubResume
if resume then
    getgenv().HubResume = nil
    State.MaxLevel = tonumber(resume.MaxLevel) or State.MaxLevel
    State.AutoSea = resume.AutoSea ~= false
    pcall(function() Ctl.MaxLevel:Set(State.MaxLevel) end)
    if resume.AutoLevel then
        pcall(function() Ctl.AutoLevel:Set(true) end)
    end
end
