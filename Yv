-- Adopt Me! Winter Event 2026 Auto-Farm
-- Delta Executor (Mobile) - Rayfield-style GUI
-- Single-file script, no placeholders

--==============================================================
-- SERVICES & UTILS
--==============================================================
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local VirtualUser = game:GetService("VirtualUser")
local StarterGui = game:GetService("StarterGui")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CollectionService = game:GetService("CollectionService")

local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()

local function getChar()
    Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    return Character
end

local function getHRP()
    local c = getChar()
    return c:FindFirstChild("HumanoidRootPart")
end

local function getHum()
    local c = getChar()
    return c:FindFirstChildOfClass("Humanoid")
end

local function safeCall(fn, ...)
    local ok, err = pcall(fn, ...)
    return ok, err
end

local function hasPrompt(inst)
    if not inst then return false end
    local ok, res = pcall(function() return inst:IsA("ProximityPrompt") end)
    return ok and res
end

local function fire(inst, ...)
    if not inst then return end
    local ok = pcall(function()
        if inst:IsA("ProximityPrompt") then
            if fireproximityprompt then fireproximityprompt(inst) end
        elseif inst:IsA("ClickDetector") then
            if fireclickdetector then fireclickdetector(inst) end
        elseif inst:IsA("TouchTransmitter") then
            if firetouchinterest then
                local hrp = getHRP()
                if hrp then firetouchinterest(hrp, inst.Parent, 0); firetouchinterest(hrp, inst.Parent, 1) end
            end
        end
    end)
    return ok
end

--==============================================================
-- STATE
--==============================================================
local State = {
    Running = false,
    Tab = "Farm",
    Gingerbread = 0,
    Status = "Idle",
    Logs = {},
    -- Toggles
    AutoMimics = true,
    AutoPix = true,
    AutoBakery = true,
    AutoGift = true,
    AutoCollect = true,
    AutoBuy = true,
    AutoRace = true,
    AutoMimicsRole = "Auto", -- Auto / Hider / Seeker
    WalkSpeed = 50,
    MoveRadius = 120,
    CollectRadius = 25,
    GiftRadius = 30,
    BuyPriority = "Reindeer Dragon,Ezo Flying Squirrel,Gingerbread Friend,Snowshoe Hare,Pom Pom Lemming,Teddy Bear Friend,Clockwork Mouse",
    -- Runtime
    CurrentTarget = nil,
    TargetLockedAt = 0,
    LastAction = 0,
    LastPixTeleport = 0,
    LastBuyCheck = 0,
}

local Logs = {}
local function log(msg)
    local t = os.date("%H:%M:%S")
    local line = "["..t.."] "..tostring(msg)
    table.insert(Logs, 1, line)
    if #Logs > 40 then table.remove(Logs) end
    if _G.__WinterUI and _G.__WinterUI.pushLog then
        safeCall(_G.__WinterUI.pushLog, line)
    end
end

--==============================================================
-- GINGERBREAD TRACKER
--==============================================================
local function updateGingerbread()
    -- Heuristic: search LocalPlayer's stats / attributes for currency
    local ok, val = pcall(function()
        local ls = LocalPlayer:FindFirstChild("leaderstats")
        if ls then
            for _, child in ipairs(ls:GetChildren()) do
                if child.Name:lower():find("gingerbread") or child.Name:lower():find("cookie") then
                    return child.Value
                end
            end
        end
        -- attribute fallback
        for _, attr in ipairs({"Gingerbread","gingerbread","Cookies","WinterCurrency"}) do
            local v = LocalPlayer:GetAttribute(attr)
            if v then return v end
        end
        -- backpack / player folder scan
        local gb = LocalPlayer:FindFirstChild("Gingerbread")
        if gb and gb:IsA("ValueBase") then return gb.Value end
        return nil
    end)
    if ok and val then State.Gingerbread = val end
end

--==============================================================
-- MOVEMENT HELPERS
--==============================================================
local function moveTo(pos)
    local hum = getHum()
    local hrp = getHRP()
    if not hum or not hrp then return end
    safeCall(function()
        hum.WalkSpeed = State.WalkSpeed
        hum:MoveTo(Vector3.new(pos.X, pos.Y, pos.Z))
    end)
end

local function faceTarget(part)
    local hrp = getHRP()
    if not hrp or not part then return end
    local pos = part.Position
    local dir = (pos - hrp.Position)
    dir = Vector3.new(dir.X, 0, dir.Z)
    if dir.Magnitude > 0.05 then
        safeCall(function()
            hrp.CFrame = CFrame.lookAt(hrp.Position, hrp.Position + dir)
        end)
    end
end

local function isNear(pos, radius)
    local hrp = getHRP()
    if not hrp then return false end
    return (hrp.Position - pos).Magnitude <= (radius or 8)
end

--==============================================================
-- TARGET SCANNER
--==============================================================
local function isIgnoredModel(inst)
    local d = inst
    for i = 1, 6 do
        if not d or d == Workspace or d == game then break end
        if d:IsA("Model") then
            local name = d.Name:lower()
            if name:find("pet") or name:find("player") or name:find("decor") or name:find("tree") and not name:find("present") then
                -- trees are allowed but only if they hold presents (handled by prompt scan)
            end
        end
        d = d.Parent
    end
    return false
end

local function findTargets(cfg)
    local results = {}
    local hrp = getHRP()
    if not hrp then return results end
    local origin = hrp.Position
    local radius = cfg.radius or 100
    local names = cfg.names

    -- ProximityPrompts
    for _, inst in ipairs(Workspace:GetDescendants()) do
        local okType = pcall(function() return inst:IsA("ProximityPrompt") or inst:IsA("ClickDetector") end)
        if okType then
            local valid = true
            if names then
                local found = false
                for _, n in ipairs(names) do
                    if inst.Name:lower():find(n) or (inst.Parent and inst.Parent.Name:lower():find(n)) then
                        found = true; break
                    end
                end
                valid = found
            end
            if valid and inst.Enabled ~= false then
                local pos
                if inst:IsA("ProximityPrompt") then
                    pos = inst.Parent and inst.Parent:IsA("BasePart") and inst.Parent.Position or (inst.Parent and inst.Parent:FindFirstChildWhichIsA("BasePart") and inst.Parent:FindFirstChildWhichIsA("BasePart").Position)
                else
                    pos = inst.Parent and inst.Parent:IsA("BasePart") and inst.Parent.Position
                end
                if pos then
                    local dist = (pos - origin).Magnitude
                    if dist <= radius then
                        table.insert(results, {inst = inst, pos = pos, dist = dist, kind = "prompt"})
                    end
                end
            end
        end
    end

    table.sort(results, function(a, b) return a.dist < b.dist end)
    return results
end

--==============================================================
-- AUTO-COLLECT (Gingerbread on floor)
--==============================================================
local function runCollect()
    if not State.AutoCollect then return end
    local hrp = getHRP()
    if not hrp then return end
    local origin = hrp.Position
    local best, bestDist = nil, math.huge
    for _, d in ipairs(Workspace:GetDescendants()) do
        if d:IsA("BasePart") or d:IsA("Model") then
            local n = d.Name:lower()
            if (n:find("gingerbread") or n:find("cookie") or n:find("wintercoin")) and not n:find("friend") and not n:find("clockwork") then
                local pos = d:IsA("Model") and (d.PrimaryPart and d.PrimaryPart.Position or (d:FindFirstChildWhichIsA("BasePart") and d:FindFirstChildWhichIsA("BasePart").Position)) or d.Position
                if pos then
                    local dist = (pos - origin).Magnitude
                    if dist <= State.CollectRadius and dist < bestDist then
                        best = d; bestDist = dist
                    end
                end
            end
        end
    end
    if best then
        local part = best:IsA("BasePart") and best or best:FindFirstChildWhichIsA("BasePart")
        if part then
            moveTo(part.Position)
            if (origin - part.Position).Magnitude < 8 then
                safeCall(function()
                    if firetouchinterest then
                        firetouchinterest(hrp, part, 0); firetouchinterest(hrp, part, 1)
                    end
                    if fireclickdetector and part:FindFirstChildOfClass("ClickDetector") then
                        fireclickdetector(part:FindFirstChildOfClass("ClickDetector"))
                    end
                end)
            end
        end
    end
end

--==============================================================
-- AUTO-GIFT (Uplifting Presents)
--==============================================================
local function runGift()
    if not State.AutoGift then return end
    local hrp = getHRP()
    if not hrp then return end
    local origin = hrp.Position
    local best, bestDist = nil, math.huge
    for _, inst in ipairs(Workspace:GetDescendants()) do
        local okType = pcall(function() return inst:IsA("ProximityPrompt") or inst:IsA("ClickDetector") end)
        if okType then
            local n = inst.Name:lower()
            local pn = inst.Parent and inst.Parent.Name:lower() or ""
            if n:find("present") or n:find("uplifting") or n:find("gift") or pn:find("present") or pn:find("tree") then
                local pos
                if inst:IsA("ProximityPrompt") then
                    local b = inst.Parent and (inst.Parent:IsA("BasePart") and inst.Parent or inst.Parent:FindFirstChildWhichIsA("BasePart"))
                    pos = b and b.Position
                else
                    pos = inst.Parent and inst.Parent:IsA("BasePart") and inst.Parent.Position
                end
                if pos then
                    local dist = (pos - origin).Magnitude
                    if dist <= State.GiftRadius and dist < bestDist then
                        best = {inst=inst, pos=pos}; bestDist = dist
                    end
                end
            end
        end
    end
    if best then
        moveTo(best.pos)
        faceTarget({Position = best.pos})
        if (origin - best.pos).Magnitude < 8 then
            fire(best.inst)
            -- also fire local Uplifting prompt if any
            Task = nil
        end
    end
end

--==============================================================
-- AUTO-BUY
--==============================================================
local BuyTargets = {
    ["Reindeer Dragon"] = 150000,
    ["Ezo Flying Squirrel"] = 70000,
    ["Gingerbread Friend"] = 32000,
    ["Snowshoe Hare"] = 30000,
    ["Pom Pom Lemming"] = 14000,
    ["Teddy Bear Friend"] = 11000,
    ["Clockwork Mouse"] = 4500,
    ["Snow Globe Box"] = 15000,
    ["Strawberry Stroller"] = 12000,
    ["Teddy Bear Hood"] = 5200,
    ["Gift Bow"] = 900,
    ["Snow Globe Throw Toy"] = 800,
}

local function getPriorityList()
    local list = {}
    for item in State.BuyPriority:gmatch("[^,]+") do
        local name = item:match("^%s*(.-)%s*$")
        if name ~= "" and BuyTargets[name] then
            table.insert(list, name)
        end
    end
    return list
end

local function runBuy()
    if not State.AutoBuy then return end
    if os.clock() - State.LastBuyCheck < 3 then return end
    State.LastBuyCheck = os.clock()
    local priority = getPriorityList()
    for _, name in ipairs(priority) do
        local price = BuyTargets[name]
        if State.Gingerbread >= price then
            -- Look for purchase prompt matching item name
            for _, inst in ipairs(Workspace:GetDescendants()) do
                local okType = pcall(function() return inst:IsA("ProximityPrompt") or inst:IsA("ClickDetector") end)
                if okType then
                    local n = (inst.Name.." "..(inst.Parent and inst.Parent.Name or "")):lower()
                    if n:find(name:lower()) or n:find(name:lower():gsub("%s+","")) then
                        local pos
                        if inst:IsA("ProximityPrompt") then
                            local b = inst.Parent and (inst.Parent:IsA("BasePart") and inst.Parent or inst.Parent:FindFirstChildWhichIsA("BasePart"))
                            pos = b and b.Position
                        else
                            pos = inst.Parent and inst.Parent:IsA("BasePart") and inst.Parent.Position
                        end
                        if pos and getHRP() then
                            local dist = (pos - getHRP().Position).Magnitude
                            if dist <= State.MoveRadius then
                                log("Buying: "..name.." ("..price..")")
                                fire(inst)
                                State.Gingerbread -= price
                                return
                            end
                        end
                    end
                end
            end
        end
    end
end

--==============================================================
-- MIMICS FARM
--==============================================================
local MimicsLastJoin = 0
local function runMimics()
    if not State.AutoMimics then return end
    -- Look for Mimics portal / join prompt
    local joinPrompt
    for _, inst in ipairs(Workspace:GetDescendants()) do
        local okType = pcall(function() return inst:IsA("ProximityPrompt") or inst:IsA("ClickDetector") end)
        if okType then
            local n = (inst.Name.." "..(inst.Parent and inst.Parent.Name or "")):lower()
            if n:find("mistletoe") or n:find("mimic") then
                joinPrompt = inst; break
            end
        end
    end
    if joinPrompt then
        local pos
        if joinPrompt:IsA("ProximityPrompt") then
            local b = joinPrompt.Parent and (joinPrompt.Parent:IsA("BasePart") and joinPrompt.Parent or joinPrompt.Parent:FindFirstChildWhichIsA("BasePart"))
            pos = b and b.Position
        else
            pos = joinPrompt.Parent and joinPrompt.Parent:IsA("BasePart") and joinPrompt.Parent.Position
        end
        if pos then
            if not isNear(pos, 12) then
                moveTo(pos)
            else
                if os.clock() - MimicsLastJoin > 4 then
                    fire(joinPrompt)
                    MimicsLastJoin = os.clock()
                    log("Joined Mistletoe Mimics")
                end
            end
        end
    end
    -- During game: auto-play by firing "Hide"/"Seek" prompts
    for _, inst in ipairs(Workspace:GetDescendants()) do
        local okType = pcall(function() return inst:IsA("ProximityPrompt") or inst:IsA("ClickDetector") end)
        if okType then
            local n = inst.Name:lower()
            if n:find("hide") or n:find("seek") or n:find("found") or n:find("catch") then
                if State.AutoMimicsRole == "Auto" or n:find(State.AutoMimicsRole:lower()) then
                    fire(inst)
                end
            end
        end
    end
end

--==============================================================
-- HOLIDAY PIX FARM
--==============================================================
local function runPix()
    if not State.AutoPix then return end
    -- find portal
    local portalPart
    for _, inst in ipairs(Workspace:GetDescendants()) do
        if inst:IsA("BasePart") then
            local n = inst.Name:lower()
            if n:find("pix") or n:find("portal") or n:find("holiday") then
                portalPart = inst; break
            end
        end
    end
    if portalPart and getHRP() then
        local dist = (portalPart.Position - getHRP().Position).Magnitude
        if dist > 15 then
            moveTo(portalPart.Position)
        else
            if os.clock() - State.LastPixTeleport > 2 then
                safeCall(function()
                    if firetouchinterest then
                        local hrp = getHRP()
                        firetouchinterest(hrp, portalPart, 0); firetouchinterest(hrp, portalPart, 1)
                    end
                end)
                State.LastPixTeleport = os.clock()
            end
        end
    end
    -- In-game: capture cameras / shutter prompts
    for _, inst in ipairs(Workspace:GetDescendants()) do
        local okType = pcall(function() return inst:IsA("ProximityPrompt") or inst:IsA("ClickDetector") or inst:IsA("TextButton") end)
        if okType then
            local n = inst.Name:lower()
            if n:find("capture") or n:find("shutter") or n:find("photo") or n:find("snap") then
                fire(inst)
            end
        end
    end
end

--==============================================================
-- BAKERY FARM
--==============================================================
local function runBakery()
    if not State.AutoBakery then return end
    local portal
    for _, inst in ipairs(Workspace:GetDescendants()) do
        if inst:IsA("BasePart") or inst:IsA("ProximityPrompt") then
            local n = (inst.Name.." "..(inst.Parent and inst.Parent.Name or "")):lower()
            if n:find("bakery") or n:find("frosting") or n:find("frenzy") then
                portal = inst; break
            end
        end
    end
    if portal then
        local pos
        if portal:IsA("ProximityPrompt") then
            local b = portal.Parent and (portal.Parent:IsA("BasePart") and portal.Parent or portal.Parent:FindFirstChildWhichIsA("BasePart"))
            pos = b and b.Position
        else pos = portal.Position end
        if pos and getHRP() then
            if (pos - getHRP().Position).Magnitude > 15 then
                moveTo(pos)
            else
                fire(portal)
            end
        end
    end
    -- Decorate: fire decorate prompts
    for _, inst in ipairs(Workspace:GetDescendants()) do
        local okType = pcall(function() return inst:IsA("ProximityPrompt") or inst:IsA("ClickDetector") end)
        if okType then
            local n = inst.Name:lower()
            if n:find("decorate") or n:find("frost") or n:find("icing") or n:find("sprinkle") then
                fire(inst)
            end
        end
    end
end

--==============================================================
-- RACE FARM
--==============================================================
local function runRace()
    if not State.AutoRace then return end
    for _, inst in ipairs(Workspace:GetDescendants()) do
        local okType = pcall(function() return inst:IsA("ProximityPrompt") or inst:IsA("ClickDetector") end)
        if okType then
            local n = (inst.Name.." "..(inst.Parent and inst.Parent.Name or "")):lower()
            if n:find("race") or n:find("sled") or n:find("skate") then
                local pos
                if inst:IsA("ProximityPrompt") then
                    local b = inst.Parent and (inst.Parent:IsA("BasePart") and inst.Parent or inst.Parent:FindFirstChildWhichIsA("BasePart"))
                    pos = b and b.Position
                else pos = inst.Parent and inst.Parent:IsA("BasePart") and inst.Parent.Position end
                if pos and getHRP() then
                    if (pos - getHRP().Position).Magnitude > 15 then
                        moveTo(pos)
                    else
                        fire(inst)
                    end
                end
            end
        end
    end
end

--==============================================================
-- MAIN LOOP
--==============================================================
local function mainLoop()
    if not State.Running then return end
    local ok, err = pcall(function()
        updateGingerbread()
        if State.AutoCollect then runCollect() end
        if State.AutoGift then runGift() end
        if State.AutoMimics then runMimics() end
        if State.AutoPix then runPix() end
        if State.AutoBakery then runBakery() end
        if State.AutoRace then runRace() end
        if State.AutoBuy then runBuy() end
    end)
    if not ok then
        log("Loop error: "..tostring(err))
    end
end

-- Run loop every 0.35s
local loopConn
local function startLoop()
    if loopConn then loopConn:Disconnect() end
    loopConn = task.spawn(function()
        while true do
            if State.Running then mainLoop() end
            task.wait(0.35)
        end
    end)
end

--==============================================================
-- GUI (Rayfield-style)
--==============================================================
local TabsDef = {
    {name="Farm", icon="❄"},
    {name="Mimics", icon="🎭"},
    {name="Holiday Pix", icon="📸"},
    {name="Bakery", icon="🧁"},
    {name="Shop", icon="🛒"},
    {name="Settings", icon="⚙"},
}

local UI = {}
local CoreGui = game:GetService("CoreGui")
local Parent = (gethui and gethui()) or CoreGui or LocalPlayer:WaitForChild("PlayerGui")

-- Cleanup old
local old = Parent:FindFirstChild("WinterFarmGUI")
if old then old:Destroy() end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "WinterFarmGUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = Parent

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.new(0, 520, 0, 380)
Main.Position = UDim2.new(0.5, -260, 0.5, -190)
Main.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true
Main.Parent = ScreenGui

local MainCorner = Instance.new("UICorner", Main); MainCorner.CornerRadius = UDim.new(0, 12)
local MainStroke = Instance.new("UIStroke", Main); MainStroke.Color = Color3.fromRGB(70, 130, 220); MainStroke.Thickness = 1.5

-- Title bar
local TitleBar = Instance.new("Frame", Main)
TitleBar.Size = UDim2.new(1, 0, 0, 40)
TitleBar.BackgroundColor3 = Color3.fromRGB(28, 28, 36)
TitleBar.BorderSizePixel = 0
local TBcorner = Instance.new("UICorner", TitleBar); TBcorner.CornerRadius = UDim.new(0, 12)

local TitleLabel = Instance.new("TextLabel", TitleBar)
TitleLabel.Size = UDim2.new(1, -80, 1, 0)
TitleLabel.Position = UDim2.new(0, 14, 0, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "❄ Winter Event 2026 · Auto-Farm"
TitleLabel.TextColor3 = Color3.fromRGB(230, 240, 255)
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextSize = 16
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left

local CloseBtn = Instance.new("TextButton", TitleBar)
CloseBtn.Size = UDim2.new(0, 28, 0, 28)
CloseBtn.Position = UDim2.new(1, -36, 0.5, -14)
CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
CloseBtn.Text = "×"
CloseBtn.TextColor3 = Color3.new(1,1,1)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 20
CloseBtn.BorderSizePixel = 0
local CBc = Instance.new("UICorner", CloseBtn); CBc.CornerRadius = UDim.new(0, 6)
CloseBtn.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)

-- Sidebar
local Sidebar = Instance.new("Frame", Main)
Sidebar.Size = UDim2.new(0, 130, 1, -40)
Sidebar.Position = UDim2.new(0, 0, 0, 40)
Sidebar.BackgroundColor3 = Color3.fromRGB(26, 26, 34)
Sidebar.BorderSizePixel = 0

local SidebarList = Instance.new("UIListLayout", Sidebar)
SidebarList.Padding = UDim.new(0, 6)
SidebarList.SortOrder = Enum.SortOrder.LayoutOrder
SidebarList.HorizontalAlignment = Enum.HorizontalAlignment.Center

local TabContent = Instance.new("Frame", Main)
TabContent.Size = UDim2.new(1, -130, 1, -40)
TabContent.Position = UDim2.new(0, 130, 0, 40)
TabContent.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
TabContent.BorderSizePixel = 0

local tabButtons = {}
local tabFrames = {}

local function createTabButton(def, index)
    local btn = Instance.new("TextButton", Sidebar)
    btn.Size = UDim2.new(1, -16, 0, 40)
    btn.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    btn.Text = "  "..def.icon.."  "..def.name
    btn.TextColor3 = Color3.fromRGB(200, 210, 230)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 14
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.BorderSizePixel = 0
    btn.LayoutOrder = index
    local c = Instance.new("UICorner", btn); c.CornerRadius = UDim.new(0, 8)
    tabButtons[def.name] = btn
    return btn
end

local function createTabFrame(def)
    local f = Instance.new("ScrollingFrame", TabContent)
    f.Size = UDim2.new(1, -20, 1, -20)
    f.Position = UDim2.new(0, 10, 0, 10)
    f.BackgroundTransparency = 1
    f.BorderSizePixel = 0
    f.ScrollBarThickness = 4
    f.CanvasSize = UDim2.new(0, 0, 0, 0)
    f.AutomaticCanvasSize = Enum.AutomaticSize.Y
    f.Visible = false
    local l = Instance.new("UIListLayout", f)
    l.Padding = UDim.new(0, 8)
    l.SortOrder = Enum.SortOrder.LayoutOrder
    tabFrames[def.name] = f
    return f
end

for i, def in ipairs(TabsDef) do
    local btn = createTabButton(def, i)
    createTabFrame(def)
    btn.MouseButton1Click:Connect(function()
        State.Tab = def.name
        for name, b in pairs(tabButtons) do
            b.BackgroundColor3 = (name == def.name) and Color3.fromRGB(70, 130, 220) or Color3.fromRGB(35, 35, 45)
            b.TextColor3 = (name == def.name) and Color3.new(1,1,1) or Color3.fromRGB(200, 210, 230)
        end
        for name, f in pairs(tabFrames) do
            f.Visible = (name == def.name)
        end
    end)
end

-- Helpers for widgets
local function makeLabel(parent, text, size)
    local l = Instance.new("TextLabel", parent)
    l.Size = UDim2.new(1, 0, 0, size or 22)
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextColor3 = Color3.fromRGB(220, 230, 250)
    l.Font = Enum.Font.Gotham
    l.TextSize = 14
    l.TextXAlignment = Enum.TextXAlignment.Left
    return l
end

local function makeToggle(parent, text, initial, callback)
    local row = Instance.new("Frame", parent)
    row.Size = UDim2.new(1, 0, 0, 34)
    row.BackgroundColor3 = Color3.fromRGB(36, 36, 46)
    row.BorderSizePixel = 0
    local c = Instance.new("UICorner", row); c.CornerRadius = UDim.new(0, 6)
    local lbl = Instance.new("TextLabel", row)
    lbl.Size = UDim2.new(1, -70, 1, 0)
    lbl.Position = UDim2.new(0, 12, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = text
    lbl.TextColor3 = Color3.fromRGB(230, 240, 250)
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 14
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    local btn = Instance.new("TextButton", row)
    btn.Size = UDim2.new(0, 46, 0, 22)
    btn.Position = UDim2.new(1, -54, 0.5, -11)
    btn.BackgroundColor3 = initial and Color3.fromRGB(70, 130, 220) or Color3.fromRGB(70, 70, 85)
    btn.Text = initial and "ON" or "OFF"
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.BorderSizePixel = 0
    local bc = Instance.new("UICorner", btn); bc.CornerRadius = UDim.new(0, 5)
    local on = initial
    btn.MouseButton1Click:Connect(function()
        on = not on
        btn.BackgroundColor3 = on and Color3.fromRGB(70, 130, 220) or Color3.fromRGB(70, 70, 85)
        btn.Text = on and "ON" or "OFF"
        if callback then callback(on) end
    end)
    return row, function(v) on = v; btn.BackgroundColor3 = v and Color3.fromRGB(70,130,220) or Color3.fromRGB(70,70,85); btn.Text = v and "ON" or "OFF" end
end

local function makeSlider(parent, text, min, max, initial, callback)
    local row = Instance.new("Frame", parent)
    row.Size = UDim2.new(1, 0, 0, 48)
    row.BackgroundColor3 = Color3.fromRGB(36, 36, 46)
    row.BorderSizePixel = 0
    local c = Instance.new("UICorner", row); c.CornerRadius = UDim.new(0, 6)
    local lbl = Instance.new("TextLabel", row)
    lbl.Size = UDim2.new(1, -20, 0, 20)
    lbl.Position = UDim2.new(0, 12, 0, 3)
    lbl.BackgroundTransparency = 1
    lbl.Text = text.." : "..tostring(initial)
    lbl.TextColor3 = Color3.fromRGB(230, 240, 250)
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 13
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    local bar = Instance.new("Frame", row)
    bar.Size = UDim2.new(1, -24, 0, 8)
    bar.Position = UDim2.new(0, 12, 0, 28)
    bar.BackgroundColor3 = Color3.fromRGB(60, 60, 75)
    bar.BorderSizePixel = 0
    local bc = Instance.new("UICorner", bar); bc.CornerRadius = UDim.new(0, 4)
    local fill = Instance.new("Frame", bar)
    fill.Size = UDim2.new((initial - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(70, 130, 220)
    fill.BorderSizePixel = 0
    local fc = Instance.new("UICorner", fill); fc.CornerRadius = UDim.new(0, 4)
    local knob = Instance.new("Frame", bar)
    knob.Size = UDim2.new(0, 14, 0, 14)
    knob.Position = UDim2.new(fill.Size.X.Scale, -7, 0.5, -7)
    knob.BackgroundColor3 = Color3.fromRGB(230, 240, 255)
    knob.BorderSizePixel = 0
    local kc = Instance.new("UICorner", knob); kc.CornerRadius = UDim.new(0, 999)
    local dragging = false
    local function setVal(x)
        local rel = math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
        local v = math.floor(min + rel * (max - min) + 0.5)
        fill.Size = UDim2.new(rel, 0, 1, 0)
        knob.Position = UDim2.new(rel, -7, 0.5, -7)
        lbl.Text = text.." : "..tostring(v)
        if callback then callback(v) end
    end
    bar.InputBegan:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            setVal(inp.Position.X)
        end
    end)
    bar.InputEnded:Connect(function(inp)
        if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    game:GetService("UserInputService").InputChanged:Connect(function(inp)
        if dragging and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
            setVal(inp.Position.X)
        end
    end)
    return row
end

local function makeButton(parent, text, callback, color)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1, 0, 0, 38)
    btn.BackgroundColor3 = color or Color3.fromRGB(70, 130, 220)
    btn.Text = text
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 14
    btn.BorderSizePixel = 0
    local c = Instance.new("UICorner", btn); c.CornerRadius = UDim.new(0, 8)
    btn.MouseButton1Click:Connect(function()
        if callback then safeCall(callback) end
    end)
    return btn
end

local function makeStatusBar(parent)
    local row = Instance.new("Frame", parent)
    row.Size = UDim2.new(1, 0, 0, 46)
    row.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    row.BorderSizePixel = 0
    local c = Instance.new("UICorner", row); c.CornerRadius = UDim.new(0, 8)
    local gbLbl = Instance.new("TextLabel", row)
    gbLbl.Name = "GBLabel"
    gbLbl.Size = UDim2.new(0.5, -10, 1, 0)
    gbLbl.Position = UDim2.new(0, 10, 0, 0)
    gbLbl.BackgroundTransparency = 1
    gbLbl.Text = "🍪 Gingerbread: 0"
    gbLbl.TextColor3 = Color3.fromRGB(255, 200, 100)
    gbLbl.Font = Enum.Font.GothamBold
    gbLbl.TextSize = 15
    gbLbl.TextXAlignment = Enum.TextXAlignment.Left
    local statusLbl = Instance.new("TextLabel", row)
    statusLbl.Name = "StatusLabel"
    statusLbl.Size = UDim2.new(0.5, -10, 1, 0)
    statusLbl.Position = UDim2.new(0.5, 5, 0, 0)
    statusLbl.BackgroundTransparency = 1
    statusLbl.Text = "● Idle"
    statusLbl.TextColor3 = Color3.fromRGB(180, 200, 220)
    statusLbl.Font = Enum.Font.Gotham
    statusLbl.TextSize = 13
    statusLbl.TextXAlignment = Enum.TextXAlignment.Right
    return row, gbLbl, statusLbl
end

local function makeLogBox(parent)
    local f = Instance.new("ScrollingFrame", parent)
    f.Size = UDim2.new(1, 0, 0, 180)
    f.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
    f.BorderSizePixel = 0
    f.ScrollBarThickness = 3
    f.AutomaticCanvasSize = Enum.AutomaticSize.Y
    local c = Instance.new("UICorner", f); c.CornerRadius = UDim.new(0, 6)
    local l = Instance.new("UIListLayout", f)
    l.Padding = UDim.new(0, 2)
    l.SortOrder = Enum.SortOrder.LayoutOrder
    return f
end

--==============================================================
-- BUILD EACH TAB
--==============================================================
local statusBar, gbLbl, statusLbl
local logBox

-- FARM TAB
do
    local f = tabFrames["Farm"]
    statusBar, gbLbl, statusLbl = makeStatusBar(f)
    local startBtn = makeButton(f, "▶  START FARMING", function()
        State.Running = not State.Running
        startBtn.Text = State.Running and "⏹  STOP FARMING" or "▶  START FARMING"
        startBtn.BackgroundColor3 = State.Running and Color3.fromRGB(200, 60, 60) or Color3.fromRGB(60, 160, 80)
        log(State.Running and "Farm started" or "Farm stopped")
    end, Color3.fromRGB(60, 160, 80))
    makeLabel(f, "── Toites d'activation ──", 20)
    makeToggle(f, "Auto-Collect (Gingerbread au sol)", State.AutoCollect, function(v) State.AutoCollect = v end)
    makeToggle(f, "Auto-Gift (Uplifting Presents)", State.AutoGift, function(v) State.AutoGift = v end)
    makeToggle(f, "Auto-Race / Patinoire", State.AutoRace, function(v) State.AutoRace = v end)
    makeToggle(f, "Auto-Buy (shop prioritaire)", State.AutoBuy, function(v) State.AutoBuy = v end)
    makeLabel(f, "── Journal ──", 20)
    logBox = makeLogBox(f)
end

-- MIMICS TAB
do
    local f = tabFrames["Mimics"]
    makeLabel(f, "Mistletoe Mimics Auto-Farm", 22)
    makeToggle(f, "Activer Auto-Mimics", State.AutoMimics, function(v) State.AutoMimics = v end)
    makeLabel(f, "Rôle préféré (Auto / Hider / Seeker):", 20)
    local roleInput = Instance.new("TextBox", f)
    roleInput.Size = UDim2.new(1, 0, 0, 32)
    roleInput.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
    roleInput.Text = State.AutoMimicsRole
    roleInput.TextColor3 = Color3.fromRGB(230, 240, 250)
    roleInput.Font = Enum.Font.Gotham
    roleInput.TextSize = 14
    roleInput.ClearTextOnFocus = false
    roleInput.BorderSizePixel = 0
    local c = Instance.new("UICorner", roleInput); c.CornerRadius = UDim.new(0, 6)
    roleInput.FocusLost:Connect(function()
        State.AutoMimicsRole = roleInput.Text
        log("Mimics rôle: "..roleInput.Text)
    end)
    makeLabel(f, "Le script rejoint automatiquement la file et joue le rôle.", 18)
    makeLabel(f, "Il clique sur les prompts Hide/Seek/Found automatiquement.", 18)
end

-- HOLIDAY PIX TAB
do
    local f = tabFrames["Holiday Pix"]
    makeLabel(f, "Holiday Pix Portal Auto-Farm (~12 000 🍪 / run)", 22)
    makeToggle(f, "Activer Auto-Holiday Pix", State.AutoPix, function(v) State.AutoPix = v end)
    makeLabel(f, "Le script :", 18)
    makeLabel(f, "  1. Marche vers le portail Holiday Pix", 18)
    makeLabel(f, "  2. Fait firetouchinterest pour entrer", 18)
    makeLabel(f, "  3. Appuie auto sur Capture / Shutter", 18)
    makeLabel(f, "  4. Gagne 12 000 Gingerbread par run", 18)
end

-- BAKERY TAB
do
    local f = tabFrames["Bakery"]
    makeLabel(f, "Frosting Frenzy Auto-Farm (Bakery)", 22)
    makeToggle(f, "Activer Auto-Bakery", State.AutoBakery, function(v) State.AutoBakery = v end)
    makeLabel(f, "Le script :", 18)
    makeLabel(f, "  1. Marche vers la Bakery / Frosting Frenzy", 18)
    makeLabel(f, "  2. Rejoint le mini-jeu coopératif", 18)
    makeLabel(f, "  3. Décore automatiquement (prompts Frost/Decorate/Icing)", 18)
end

-- SHOP TAB
do
    local f = tabFrames["Shop"]
    makeLabel(f, "Auto-Buy · Priorité (séparé par des virgules)", 20)
    local input = Instance.new("TextBox", f)
    input.Size = UDim2.new(1, 0, 0, 40)
    input.BackgroundColor3 = Color3.fromRGB(40, 40, 52)
    input.Text = State.BuyPriority
    input.TextColor3 = Color3.fromRGB(230, 240, 250)
    input.Font = Enum.Font.Gotham
    input.TextSize = 12
    input.TextWrapped = true
    input.ClearTextOnFocus = false
    input.BorderSizePixel = 0
    local c = Instance.new("UICorner", input); c.CornerRadius = UDim.new(0, 6)
    input.FocusLost:Connect(function()
        State.BuyPriority = input.Text
        log("Priorité mise à jour")
    end)
    makeLabel(f, "── Catalogue Gingerbread ──", 20)
    local shopItems = {
        {"Reindeer Dragon", 150000, "Holiday Pix"},
        {"Ezo Flying Squirrel", 70000, "Toy Store"},
        {"Gingerbread Friend", 32000, "Bakery"},
        {"Snowshoe Hare", 30000, "Holiday Pix"},
        {"Pom Pom Lemming", 14000, "Holiday Pix"},
        {"Teddy Bear Friend", 11000, "Toy Store"},
        {"Snow Globe Box", 15000, "Bakery"},
        {"Clockwork Mouse", 4500, "Toy Store"},
        {"Strawberry Stroller", 12000, "Toy Store"},
        {"Teddy Bear Hood", 5200, "Toy Store"},
        {"Gift Bow", 900, "Toy Store"},
        {"Snow Globe Throw Toy", 800, "Bakery"},
    }
    for _, it in ipairs(shopItems) do
        local row = Instance.new("Frame", f)
        row.Size = UDim2.new(1, 0, 0, 28)
        row.BackgroundColor3 = Color3.fromRGB(36, 36, 46)
        row.BorderSizePixel = 0
        local rc = Instance.new("UICorner", row); rc.CornerRadius = UDim.new(0, 5)
        local n = Instance.new("TextLabel", row)
        n.Size = UDim2.new(0.6, 0, 1, 0)
        n.Position = UDim2.new(0, 10, 0, 0)
        n.BackgroundTransparency = 1
        n.Text = it[1].."  ["..it[3].."]"
        n.TextColor3 = Color3.fromRGB(230, 240, 250)
        n.Font = Enum.Font.Gotham
        n.TextSize = 13
        n.TextXAlignment = Enum.TextXAlignment.Left
        local p = Instance.new("TextLabel", row)
        p.Size = UDim2.new(0.4, 0, 1, 0)
        p.Position = UDim2.new(0.6, 0, 0, 0)
        p.BackgroundTransparency = 1
        p.Text = "🍪 "..tostring(it[2])
        p.TextColor3 = Color3.fromRGB(255, 200, 100)
        p.Font = Enum.Font.GothamBold
        p.TextSize = 13
        p.TextXAlignment = Enum.TextXAlignment.Right
    end
end

-- SETTINGS TAB
do
    local f = tabFrames["Settings"]
    makeLabel(f, "⚙ Paramètres", 22)
    makeSlider(f, "WalkSpeed", 16, 200, State.WalkSpeed, function(v) State.WalkSpeed = v end)
    makeSlider(f, "Move Radius", 30, 300, State.MoveRadius, function(v) State.MoveRadius = v end)
    makeSlider(f, "Collect Radius", 5, 80, State.CollectRadius, function(v) State.CollectRadius = v end)
    makeSlider(f, "Gift Radius", 5, 80, State.GiftRadius, function(v) State.GiftRadius = v end)
    makeLabel(f, "── Statut ──", 20)
    local refresh = makeButton(f, "🔄 Rafraîchir Gingerbread", function()
        updateGingerbread()
        gbLbl.Text = "🍪 Gingerbread: "..tostring(State.Gingerbread)
        log("Gingerbread rafraîchi: "..tostring(State.Gingerbread))
    end, Color3.fromRGB(70, 130, 220))
    makeButton(f, "🧪 Test Auto-Gift (1 fois)", function()
        State.AutoGift = true; runGift(); log("Test Auto-Gift")
    end, Color3.fromRGB(90, 150, 90))
    makeButton(f, "🧪 Test Auto-Collect (1 fois)", function()
        State.AutoCollect = true; runCollect(); log("Test Auto-Collect")
    end, Color3.fromRGB(90, 150, 90))
    makeLabel(f, "── Infos ──", 20)
    makeLabel(f, "Delta Executor · Winter Event 2026", 16)
    makeLabel(f, "Multiplieur 1.25x activable via 50 Robux (in-game)", 16)
end

--==============================================================
-- UI UPDATER
--==============================================================
local function pushLog(line)
    local lbl = Instance.new("TextLabel", logBox)
    lbl.Size = UDim2.new(1, -8, 0, 18)
    lbl.BackgroundTransparency = 1
    lbl.Text = line
    lbl.TextColor3 = Color3.fromRGB(200, 210, 230)
    lbl.Font = Enum.Font.Code
    lbl.TextSize = 11
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.TextTruncate = Enum.TextTruncate.AtEnd
    logBox.CanvasPosition = Vector2.new(0, 0)
end

_G.__WinterUI = { pushLog = pushLog }

-- Update status/GB periodically
task.spawn(function()
    while ScreenGui.Parent do
        pcall(function()
            updateGingerbread()
            if gbLbl then gbLbl.Text = "🍪 Gingerbread: "..tostring(State.Gingerbread) end
            if statusLbl then
                if State.Running then
                    statusLbl.Text = "● Running"
                    statusLbl.TextColor3 = Color3.fromRGB(100, 220, 120)
                else
                    statusLbl.Text = "● Idle"
                    statusLbl.TextColor3 = Color3.fromRGB(180, 200, 220)
                end
            end
        end)
        task.wait(0.5)
    end
end)

-- Configure anti-idle
safeCall(function()
    LocalPlayer.Idled:Connect(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end)

-- Hook character spawn
safeCall(function()
    LocalPlayer.CharacterAdded:Connect(function(c)
        Character = c
        task.wait(1)
        local hum = c:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = State.WalkSpeed end
        log("Personnage respawn")
    end)
end)

-- Start loop
startLoop()

log("GUI prête. Clique START FARMING pour commencer.")
log("Mimics / Pix / Bakery / Gift / Collect / Buy / Race : configurés.")
