-- 67Cheats v2.47.0 | WindUI | Aim, ESP, Moviment, Misc, Fps, Credits
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local Stats = game:GetService("Stats")
local MarketplaceService = game:GetService("MarketplaceService")
local lp = Players.LocalPlayer
local camera = workspace.CurrentCamera

if getgenv().C67Cleanup then pcall(getgenv().C67Cleanup) end
local alive = true
local connections = {}
local function track(c) table.insert(connections, c) return c end

------------------------------------------------------------------
-- WINDUI + TEMA (rosa esbranquicado puxado pro rosa, fundo semitransparente, letras rosa-vinho)
------------------------------------------------------------------
local okLoad, WindUI = pcall(function()
    return loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()
end)
if not okLoad or not WindUI then
    warn("67Cheats: WindUI falhou ao carregar.")
    return
end

local themeOk = pcall(function()
    WindUI.TransparencyValue = 0.3
    WindUI:AddTheme({
        Name = "RosaVinho",
        Accent = Color3.fromHex("#ff7fb0"),
        Dialog = Color3.fromHex("#ffdceb"),
        Outline = Color3.fromHex("#ff9cc2"),
        Text = Color3.fromHex("#8a1f55"),
        Placeholder = Color3.fromHex("#b25a86"),
        Background = Color3.fromHex("#ffd3e6"),
        Button = Color3.fromHex("#ffb8d5"),
        Icon = Color3.fromHex("#8a1f55"),
    })
end)
if themeOk then pcall(function() WindUI:SetTheme("RosaVinho") end) end

local Window = WindUI:CreateWindow({
    Title = "67Cheats",
    Icon = "heart",
    Author = "nexus",
    Folder = "67Cheats",
    Transparent = true,
    Theme = themeOk and "RosaVinho" or nil,
})

local function notify(text)
    pcall(function() WindUI:Notify({ Title = "67Cheats", Content = text, Duration = 3 }) end)
end

------------------------------------------------------------------
-- STATE
------------------------------------------------------------------
local State = {
    AimOn = false, AimPart = "Head", AimSpeed = 30, AimFov = 150, AimShowFov = false, AimHold = true,
    WallCheck = true, TeamCheck = true, UseWhitelist = false,
    EspOn = false, EspLine = false, EspBox = false, EspHp = false, EspDist = false,
    EspHighlight = false, EspNick = false, EspTeamCheck = false, EspMaxDist = 1000,
    SpeedOn = false, Speed = 40, SpeedMethod = "Velocity",
    JumpOn = false, Jump = 60, JumpMethod = "Velocity",
    BlinkDist = 25, BlinkKey = false,
}
local whitelist = {}

------------------------------------------------------------------
-- HELPERS
------------------------------------------------------------------
local function getRoot(p) local c = p and p.Character return c and c:FindFirstChild("HumanoidRootPart") end
local function getHum(p) local c = p and p.Character return c and c:FindFirstChildOfClass("Humanoid") end
local function sameTeam(p) return p.Team ~= nil and lp.Team ~= nil and p.Team == lp.Team end
local function isWhitelisted(p)
    return whitelist[p.Name:lower()] or whitelist[p.DisplayName:lower()] or false
end
local function torsoOf(char)
    return char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso") or char:FindFirstChild("HumanoidRootPart")
end

local rp = RaycastParams.new()
rp.FilterType = Enum.RaycastFilterType.Exclude
rp.IgnoreWater = true

local function visible(part, char)
    rp.FilterDescendantsInstances = { lp.Character, camera }
    local origin = camera.CFrame.Position
    local res = workspace:Raycast(origin, part.Position - origin, rp)
    return res == nil or res.Instance:IsDescendantOf(char)
end

------------------------------------------------------------------
-- AIM ASSIST
------------------------------------------------------------------
local function getTarget()
    local best, bestD = nil, State.AimFov
    local center = camera.ViewportSize / 2
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= lp and not (State.TeamCheck and sameTeam(p)) and not (State.UseWhitelist and isWhitelisted(p)) then
            local char, hum = p.Character, getHum(p)
            if char and hum and hum.Health > 0 then
                local part = State.AimPart == "Head" and char:FindFirstChild("Head") or torsoOf(char)
                if part then
                    local sp, on = camera:WorldToViewportPoint(part.Position)
                    if on and sp.Z > 0 then
                        local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
                        if d < bestD and (not State.WallCheck or visible(part, char)) then
                            best, bestD = part, d
                        end
                    end
                end
            end
        end
    end
    return best
end

local AIM_BIND = "C67AimAssist"
pcall(function() RunService:UnbindFromRenderStep(AIM_BIND) end)
RunService:BindToRenderStep(AIM_BIND, Enum.RenderPriority.Camera.Value + 1, function()
    if not State.AimOn then return end
    if State.AimHold and UIS.KeyboardEnabled and not UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        return
    end
    camera = workspace.CurrentCamera or camera
    local t = getTarget()
    if t then
        local alpha = math.clamp(State.AimSpeed / 100, 0.01, 1)
        local pos = camera.CFrame.Position
        camera.CFrame = camera.CFrame:Lerp(CFrame.lookAt(pos, t.Position), alpha)
    end
end)

------------------------------------------------------------------
-- ESP
------------------------------------------------------------------
local function newDraw(kind, props)
    local d = Drawing.new(kind)
    for k, v in pairs(props) do d[k] = v end
    return d
end

local PINK = Color3.fromRGB(255, 105, 160)
local LIGHT = Color3.fromRGB(255, 225, 240)

local esp = {}
local highlights = {}
local hlParent = CoreGui
pcall(function() if gethui then hlParent = gethui() end end)

local fovCircle = newDraw("Circle", { Thickness = 1, NumSides = 64, Filled = false, Color = PINK, Visible = false })

local function mkEsp(p)
    if p == lp or esp[p] then return end
    esp[p] = {
        line = newDraw("Line", { Thickness = 1, Color = PINK, Visible = false }),
        box = newDraw("Square", { Thickness = 1, Filled = false, Color = PINK, Visible = false }),
        hpBg = newDraw("Line", { Thickness = 4, Color = Color3.new(0, 0, 0), Visible = false }),
        hp = newDraw("Line", { Thickness = 2, Color = Color3.fromRGB(0, 255, 0), Visible = false }),
        nick = newDraw("Text", { Size = 13, Center = true, Outline = true, Color = LIGHT, Visible = false }),
        dist = newDraw("Text", { Size = 12, Center = true, Outline = true, Color = LIGHT, Visible = false }),
    }
end

local function clearHighlight(p)
    if highlights[p] then
        pcall(function() highlights[p]:Destroy() end)
        highlights[p] = nil
    end
end

local function rmEsp(p)
    if esp[p] then
        for _, d in pairs(esp[p]) do pcall(function() d:Remove() end) end
        esp[p] = nil
    end
    clearHighlight(p)
end

local function setHighlight(p, char)
    local h = highlights[p]
    if not h or not h.Parent then
        h = Instance.new("Highlight")
        h.FillColor = Color3.fromRGB(255, 127, 176)
        h.OutlineColor = Color3.fromRGB(138, 31, 85)
        h.FillTransparency = 0.6
        h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        pcall(function() h.Parent = hlParent end)
        highlights[p] = h
    end
    h.Adornee = char
    h.Enabled = true
end

local function hideEsp(e)
    for _, d in pairs(e) do d.Visible = false end
end

for _, p in ipairs(Players:GetPlayers()) do mkEsp(p) end
track(Players.PlayerAdded:Connect(mkEsp))
track(Players.PlayerRemoving:Connect(rmEsp))

track(RunService.RenderStepped:Connect(function()
    camera = workspace.CurrentCamera or camera
    local vp = camera.ViewportSize

    fovCircle.Position = vp / 2
    fovCircle.Radius = State.AimFov
    fovCircle.Visible = State.AimOn and State.AimShowFov

    for p, e in pairs(esp) do
        hideEsp(e)
        local char, hum, root = p.Character, getHum(p), getRoot(p)
        local show = State.EspOn and char ~= nil and hum ~= nil and root ~= nil and hum.Health > 0
            and not (State.EspTeamCheck and sameTeam(p))
        local dist = 0
        if show then
            dist = (camera.CFrame.Position - root.Position).Magnitude
            if dist > State.EspMaxDist then show = false end
        end

        if show and State.EspHighlight then setHighlight(p, char) else clearHighlight(p) end

        if show then
            local top, onTop = camera:WorldToViewportPoint(root.Position + Vector3.new(0, 3, 0))
            local bot, onBot = camera:WorldToViewportPoint(root.Position - Vector3.new(0, 3.5, 0))
            if onTop and onBot and top.Z > 0 then
                local h = math.abs(bot.Y - top.Y)
                local w = h / 2
                local x, y = top.X - w / 2, top.Y

                if State.EspLine then
                    e.line.From = Vector2.new(vp.X / 2, vp.Y)
                    e.line.To = Vector2.new(bot.X, bot.Y)
                    e.line.Visible = true
                end
                if State.EspBox then
                    e.box.Position = Vector2.new(x, y)
                    e.box.Size = Vector2.new(w, h)
                    e.box.Visible = true
                end
                if State.EspHp then
                    local pct = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
                    local bx = x - 5
                    e.hpBg.From = Vector2.new(bx, y + h)
                    e.hpBg.To = Vector2.new(bx, y)
                    e.hpBg.Visible = true
                    e.hp.From = Vector2.new(bx, y + h)
                    e.hp.To = Vector2.new(bx, y + h - h * pct)
                    e.hp.Color = Color3.fromRGB(255 * (1 - pct), 255 * pct, 60)
                    e.hp.Visible = true
                end
                if State.EspNick then
                    e.nick.Text = p.DisplayName
                    e.nick.Position = Vector2.new(top.X, y - 16)
                    e.nick.Visible = true
                end
                if State.EspDist then
                    e.dist.Text = string.format("%.0fm", dist)
                    e.dist.Position = Vector2.new(top.X, y + h + 2)
                    e.dist.Visible = true
                end
            end
        end
    end
end))

------------------------------------------------------------------
-- MOVIMENTO (cada opcao roda no proprio loop a 0.01s)
------------------------------------------------------------------
local speedToken, jumpToken = 0, 0
local origWalk, origJump = 16, 50

local function startSpeed()
    speedToken = speedToken + 1
    local my = speedToken
    local hum0 = getHum(lp)
    if hum0 then origWalk = hum0.WalkSpeed end
    task.spawn(function()
        while alive and State.SpeedOn and my == speedToken do
            local hum, root = getHum(lp), getRoot(lp)
            if hum and root and hum.Health > 0 then
                if State.SpeedMethod == "WalkSpeed" then
                    hum.WalkSpeed = State.Speed
                elseif hum.MoveDirection.Magnitude > 0 then
                    local v = root.AssemblyLinearVelocity
                    local d = hum.MoveDirection * State.Speed
                    root.AssemblyLinearVelocity = Vector3.new(d.X, v.Y, d.Z)
                end
            end
            task.wait(0.01)
        end
    end)
end

local function stopSpeed()
    speedToken = speedToken + 1
    local hum = getHum(lp)
    if hum and State.SpeedMethod == "WalkSpeed" then hum.WalkSpeed = origWalk end
end

local function startJump()
    jumpToken = jumpToken + 1
    local my = jumpToken
    local hum0 = getHum(lp)
    if hum0 then origJump = hum0.JumpPower end
    task.spawn(function()
        while alive and State.JumpOn and my == jumpToken do
            local hum, root = getHum(lp), getRoot(lp)
            if hum and root and hum.Health > 0 then
                if State.JumpMethod == "JumpPower" then
                    hum.UseJumpPower = true
                    hum.JumpPower = State.Jump
                elseif hum.Jump and hum.FloorMaterial ~= Enum.Material.Air then
                    local v = root.AssemblyLinearVelocity
                    root.AssemblyLinearVelocity = Vector3.new(v.X, State.Jump, v.Z)
                end
            end
            task.wait(0.01)
        end
    end)
end

local function stopJump()
    jumpToken = jumpToken + 1
    local hum = getHum(lp)
    if hum and State.JumpMethod == "JumpPower" then hum.JumpPower = origJump end
end

------------------------------------------------------------------
-- BLINK (atravessa paredes: sem raycast, vai direto pro ponto final)
------------------------------------------------------------------
local function blink()
    local root = getRoot(lp)
    if not root then notify("Sem personagem.") return end
    local look = camera.CFrame.LookVector
    local dir = Vector3.new(look.X, 0, look.Z)
    if dir.Magnitude < 0.01 then return end
    dir = dir.Unit
    local dest = root.Position + dir * State.BlinkDist
    root.CFrame = CFrame.new(dest, dest + dir)
    root.AssemblyLinearVelocity = Vector3.zero
    root.AssemblyAngularVelocity = Vector3.zero
end

track(UIS.InputBegan:Connect(function(input, processed)
    if processed or not State.BlinkKey then return end
    if input.KeyCode == Enum.KeyCode.E then pcall(blink) end
end))

------------------------------------------------------------------
-- UI HELPERS
------------------------------------------------------------------
local function tgl(tab, title, key, def, desc, cb)
    tab:Toggle({
        Title = title, Desc = desc, Default = def, Value = def,
        Callback = function(v)
            State[key] = v
            if cb then cb(v) end
        end,
    })
end
local function sld(tab, title, key, min, max, def)
    tab:Slider({
        Title = title, Step = 1, Value = { Min = min, Max = max, Default = def },
        Callback = function(v) State[key] = v end,
    })
end
local function dd(tab, title, key, values)
    tab:Dropdown({ Title = title, Values = values, Value = values[1], Callback = function(v) State[key] = v end })
end
local function setPara(p, title, desc)
    if not pcall(function() p:SetDesc(desc) end) then
        pcall(function() p:SetTitle(title .. ": " .. desc) end)
    end
end

------------------------------------------------------------------
-- ABAS
------------------------------------------------------------------
local TabAim = Window:Tab({ Title = "Aim", Icon = "crosshair" })
local TabEsp = Window:Tab({ Title = "ESP", Icon = "eye" })
local TabMove = Window:Tab({ Title = "Moviment", Icon = "zap" })
local TabMisc = Window:Tab({ Title = "Misc", Icon = "sparkles" })
local TabFps = Window:Tab({ Title = "Fps", Icon = "activity" })
local TabCredits = Window:Tab({ Title = "Credits", Icon = "star" })

-- Aim
TabAim:Section({ Title = "Aim Assist" })
tgl(TabAim, "Aim Assist", "AimOn", false)
dd(TabAim, "Mirar em", "AimPart", { "Head", "Torso" })
sld(TabAim, "Velocidade", "AimSpeed", 1, 100, 30)
sld(TabAim, "FOV", "AimFov", 20, 600, 150)
tgl(TabAim, "Mostrar FOV", "AimShowFov", false)
tgl(TabAim, "Segurar botão direito (PC)", "AimHold", true, "No celular fica sempre ativo")
TabAim:Section({ Title = "Checks" })
tgl(TabAim, "Wall Check", "WallCheck", true)
tgl(TabAim, "Team Check", "TeamCheck", true)
TabAim:Section({ Title = "Whitelist" })
tgl(TabAim, "Usar whitelist", "UseWhitelist", false, "Jogadores da lista não são mirados")
TabAim:Input({
    Title = "Whitelist",
    Desc = "Nicks separados por vírgula",
    Placeholder = "nick1, nick2",
    Callback = function(text)
        whitelist = {}
        for name in string.gmatch(tostring(text), "[^,]+") do
            local n = string.match(name, "^%s*(.-)%s*$"):lower()
            if n ~= "" then whitelist[n] = true end
        end
    end,
})

-- ESP
TabEsp:Section({ Title = "ESP" })
tgl(TabEsp, "ESP Enable", "EspOn", false)
tgl(TabEsp, "ESP Line", "EspLine", false)
tgl(TabEsp, "ESP Box", "EspBox", false)
tgl(TabEsp, "ESP HP", "EspHp", false)
tgl(TabEsp, "ESP Distance", "EspDist", false)
tgl(TabEsp, "ESP Highlight", "EspHighlight", false)
tgl(TabEsp, "ESP Nick", "EspNick", false)
tgl(TabEsp, "Ignorar meu time", "EspTeamCheck", false)
sld(TabEsp, "Distância máxima", "EspMaxDist", 50, 3000, 1000)

-- Moviment
TabMove:Section({ Title = "Velocidade" })
tgl(TabMove, "Velocidade", "SpeedOn", false, "Roda a cada 0.01s", function(v)
    if v then startSpeed() else stopSpeed() end
end)
sld(TabMove, "Valor da velocidade", "Speed", 16, 300, 40)
dd(TabMove, "Método da velocidade", "SpeedMethod", { "Velocity", "WalkSpeed" })
TabMove:Section({ Title = "JumpPower" })
tgl(TabMove, "JumpPower", "JumpOn", false, "Roda a cada 0.01s", function(v)
    if v then startJump() else stopJump() end
end)
sld(TabMove, "Valor do jumppower", "Jump", 20, 300, 60)
dd(TabMove, "Método do jumppower", "JumpMethod", { "Velocity", "JumpPower" })

-- Misc (Blink)
TabMisc:Section({ Title = "Blink" })
sld(TabMisc, "Distância do Blink", "BlinkDist", 5, 200, 25)
TabMisc:Button({
    Title = "Blink (atravessa parede)",
    Callback = function() pcall(blink) end,
})
tgl(TabMisc, "Blink com a tecla E (PC)", "BlinkKey", false)

-- Fps
TabFps:Section({ Title = "Desempenho" })
local fpsLabel = TabFps:Paragraph({ Title = "FPS", Desc = "calculando..." })
local pingLabel = TabFps:Paragraph({ Title = "Ping", Desc = "calculando..." })
local memLabel = TabFps:Paragraph({ Title = "Memory", Desc = "calculando..." })

local frames, fpsAccum = 0, 0
track(RunService.RenderStepped:Connect(function(dt)
    frames = frames + 1
    fpsAccum = fpsAccum + dt
end))

task.spawn(function()
    while alive do
        task.wait(0.5)
        local fps = fpsAccum > 0 and (frames / fpsAccum) or 0
        frames, fpsAccum = 0, 0

        local ping = 0
        pcall(function() ping = Stats.Network.ServerStatsItem["Data Ping"]:GetValue() end)
        local mem = 0
        pcall(function() mem = Stats:GetTotalMemoryUsageMb() end)

        setPara(fpsLabel, "FPS", string.format("%.0f fps", fps))
        setPara(pingLabel, "Ping", string.format("%.0f ms", ping))
        setPara(memLabel, "Memory", string.format("%.0f MB", mem))
    end
end)

-- Credits
TabCredits:Section({ Title = "Credits" })
TabCredits:Paragraph({ Title = "Creator: Admiuj", Desc = "Discord: pdv.wk" })

TabCredits:Section({ Title = "Info" })
TabCredits:Paragraph({ Title = "Version", Desc = "2.47.0" })
local gameLabel = TabCredits:Paragraph({ Title = "Game", Desc = tostring(game.PlaceId) })
TabCredits:Paragraph({ Title = "Nick", Desc = lp.Name })
TabCredits:Paragraph({ Title = "UserID", Desc = tostring(lp.UserId) })

TabCredits:Section({ Title = "Cargos" })
TabCredits:Paragraph({ Title = "Cargo", Desc = "Xiter" })
TabCredits:Paragraph({ Title = "Rank", Desc = "Xiter" })

task.spawn(function()
    local ok, info = pcall(function() return MarketplaceService:GetProductInfo(game.PlaceId) end)
    local nome = (ok and info and info.Name) or "desconhecido"
    setPara(gameLabel, "Game", nome .. " (" .. tostring(game.PlaceId) .. ")")
end)

------------------------------------------------------------------
-- CLEANUP
------------------------------------------------------------------
getgenv().C67Cleanup = function()
    alive = false
    State.SpeedOn, State.JumpOn = false, false
    pcall(stopSpeed)
    pcall(stopJump)
    pcall(function() RunService:UnbindFromRenderStep(AIM_BIND) end)
    for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
    connections = {}
    for p in pairs(esp) do rmEsp(p) end
    pcall(function() fovCircle:Remove() end)
    pcall(function() Window:Destroy() end)
end

notify("Carregado.")
