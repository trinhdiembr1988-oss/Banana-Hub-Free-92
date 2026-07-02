local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local HttpService = game:GetService("HttpService")
local TeleportService = game:GetService("TeleportService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local VirtualUser = game:GetService("VirtualUser")
local Lighting = game:GetService("Lighting")
local CollectionService = game:GetService("CollectionService")
local Stats = game:GetService("Stats")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Remotes = ReplicatedStorage:WaitForChild("Remotes")
local CommF_Remote = Remotes:WaitForChild("CommF_")

-- PLAYER
local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui", 5)
local MainGui = PlayerGui:WaitForChild("Main", 5)

-- CHARACTER
local Character = Player.Character or Player.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local HumanoidRootPart = Character:WaitForChild("HumanoidRootPart")

-- FISHING
local RFCraft = ReplicatedStorage:WaitForChild("Modules"):WaitForChild("Net"):WaitForChild("RF/Craft")
l)ocal FishReplicated = ReplicatedStorage:WaitForChild("FishReplicated")
local FishingRequest = FishReplicated:WaitForChild("FishingRequest")
local FishingConfig = require(FishReplicated.FishingClient.Config)
local JobsRemoteFunction = ReplicatedStorage:WaitForChild("Modules"):WaitForChild("Net"):WaitForChild("RF/JobsRemoteFunction")
local JobToolAbilities = ReplicatedStorage:WaitForChild("Modules"):WaitForChild("Net"):WaitForChild("RF/JobToolAbilities")
local GetWaterHeightAtLocation = require(ReplicatedStorage.Util.GetWaterHeightAtLocation)

-- WEBHOOK
local reportWebhookURL = "https://discord.com/api/webhooks/1470044798202151134/4uLMDv_QBhalhhsoo9XnNEBmnLKOQ4xIhJgO91tTBBDwkZ3_eyojKnHWrmtfLoLHH1sZ"
local ideasWebhookURL = "https://discord.com/api/webhooks/1470044798202151134/4uLMDv_QBhalhhsoo9XnNEBmnLKOQ4xIhJgO91tTBBDwkZ3_eyojKnHWrmtfLoLHH1sZ"

-- EXPLOIT
local executor = getexecutorname() or identifyexecutor()
if executor then
    if
            string.find(executor, "Bunni") or 
            string.find(executor, "FluxusZ") or 
            string.find(executor, "Delta") or 
            string.find(executor, "Arceus") or
            string.find(executor, "Xeno") or
            string.find(executor, "Swift") or
            string.find(executor, "Awp") or
            string.find(executor, "Volcano") or
            string.find(executor, "Argon") or
            string.find(executor, "Macsploit") or
            string.find(executor, "Potassium") or
            string.find(executor, "CodeX") or
            string.find(executor, "Velocity") or
            string.find(executor, "Romix")
     then
        print("ok")
    else
        game.Players.LocalPlayer:Kick("Please use Delta Exploit or PC use volcano or Exploit paid!")
    end
end

function playDlg(id)
    local rs = game:GetService("ReplicatedStorage")
    local dlgCtrl = require(rs.DialogueController)
    local dlgList = require(rs.DialoguesList)

    for k, v in pairs(dlgList) do
        if tostring(k) == id then
            dlgCtrl:Start(v)
        end
    end
end

-- WORLD CHECK
local placeId = game.PlaceId
local World1 = game.PlaceId == 2753915549 or 85211729168715 or 73902483975735
local World2 = game.PlaceId == 4442272183 or 79091703265657 or 73902483975735
local World3 = game.PlaceId == 7449423635 or 85211729168715 or 73902483975735
local Sea = World1 or World2 or World3

-- GAME REFERENCES (giữ từ script cũ)
local Enemies = Workspace.Enemies
local replicated = ReplicatedStorage
local plr = Player
local Root = HumanoidRootPart
local Lv = Player.Data.Level.Value
local TeamSelf = Player.Team
local Energy = Character.Energy.Value
local vim1 = VirtualInputManager
local vim2 = VirtualUser
local TW = TweenService

-- NOTIFICATION CONFIG
local lastNotificationTime = 0
local notificationCooldown = 10

-- ALIASES để tương thích với code cũ
local ply = Players
local replicated = ReplicatedStorage
local RunSer = RunService

-- Khai báo với local
local Boss = {}
local BringConnections = {}
local MaterialList = {}
local NPCList = {}  
local shouldTween = false
local SoulGuitar = false
local KenTest = true
local debug = false
local Brazier1 = false
local Brazier2 = false
local Brazier3 = false  
local Sec = 0.1
local ClickState = 0
local Num_self = 25

-- Team mặc định
getgenv().Team = getgenv().Team or "Pirates"

repeat 
    local start = plr.PlayerGui:WaitForChild("Main"):WaitForChild("Loading") 
    wait() 
until start and game:IsLoaded()

-- Thiết lập team
if getgenv().Team == "Pirates" then
    replicated.Remotes.CommF_:InvokeServer("SetTeam", "Pirates")
elseif getgenv().Team == "Marines" then
    replicated.Remotes.CommF_:InvokeServer("SetTeam", "Marines")
else
    replicated.Remotes.CommF_:InvokeServer("SetTeam", "Pirates")
end

local fruitsOnSale = {}
local function addCommas(number)
    local formatted = tostring(number)
    while true do  
        formatted, k = formatted:gsub("^(-?%d+)(%d%d%d)", '%1,%2')
        if k == 0 then break end
    end
    return formatted
end
for _, fruitData in pairs(replicated.Remotes.CommF_:InvokeServer("GetFruits",true)) do
    if fruitData["OnSale"] == true then
        local priceWithCommas = addCommas(fruitData["Price"])
        local fruitInfo = fruitData["Name"]
        table.insert(fruitsOnSale, fruitInfo)
    end
end
local Nms = {}
for _, fruitData in pairs(replicated.Remotes.CommF_:InvokeServer("GetFruits",false)) do
    if fruitData["OnSale"] == true then
        local price = addCommas(fruitData["Price"])
        local NormalInFO = fruitData["Name"]
        table.insert(Nms, NormalInFO)
    end
end

if World1 then
    Boss = {
        "The Gorilla King",
        "Bobby",
        "The Saw",
        "Yeti",
        "Mob Leader",
        "Vice Admiral",
        "Saber Expert",
        "Warden",
        "Chief Warden",
        "Swan",
        "Magma Admiral",
        "Fishman Lord",
        "Wysper",
        "Thunder God",
        "Cyborg",
        "Ice Admiral",
        "Greybeard"
    }
elseif World2 then
    Boss = {
        "Diamond",
        "Jeremy",
        "Fajita",
        "Don Swan",
        "Smoke Admiral",
        "Awakened Ice Admiral",
        "Tide Keeper",
        "Darkbeard",
        "Cursed Captain",
        "Order"
    }
elseif World3 then
    Boss = {
        "Tyrant of the Skies",
        "Stone",
        "Hydra Leader",
        "Kilo Admiral",
        "Captain Elephant",
        "Beautiful Pirate",
        "Cake Queen",
        "Longma",
        "Soul Reaper"
    }
end
if World1 then
    MaterialList = {"Leather + Scrap Metal", "Angel Wings", "Magma Ore", "Fish Tail"}
elseif World2 then
    MaterialList = {
        "Leather + Scrap Metal",
        "Radioactive Material",
        "Ectoplasm",
        "Mystic Droplet",
        "Magma Ore",
        "Vampire Fang"
    }
elseif World3 then
    MaterialList = {
        "Scrap Metal",
        "Demonic Wisp",
        "Conjured Cocoa",
        "Dragon Scale",
        "Gunpowder",
        "Fish Tail",
        "Mini Tusk"
    }
end
local DungeonTables = {
    "Flame",
    "Ice",
    "Quake",
    "Light",
    "Dark",
    "String",
    "Rumble",
    "Magma",
    "Human: Buddha",
    "Sand",
    "Bird: Phoenix",
    "Dough"
}
local ListSeaBoat = {
    "Guardian",
    "PirateGrandBrigade",
    "MarineGrandBrigade",
    "PirateBrigade",
    "MarineBrigade",
    "PirateSloop",
    "MarineSloop",
    "Beast Hunter"
}

code = {
    "LIGHTNINGABUSE",
    "1LOSTADMIN",
    "ADMINFIGHT",
    "NOMOREHACK",
    "BANEXPLOIT",
    "krazydares",
    "TRIPLEABUSE",
    "24NOADMIN",
    "REWARDFUN",
    "Chandler",
    "NEWTROLL",
    "KITT_RESET",
    "Magicbus",
    "Starcodeheo",
    "fudd10_v2",
    "Sub2UncleKizaru",
    "Fudd10",
    "Bignews",
    "SECRET_ADMIN",
    "SUB2GAMERROBOT_RESET1",
    "SUB2OFFICIALNOOBIE",
    "AXIORE",
    "BIGNEWS",
    "BLUXXY",
    "CHANDLER",
    "ENYU_IS_PRO",
    "FUDD10",
    "FUDD10_V2",
    "KITTGAMING",
    "MAGICBUS",
    "STARCODEHEO",
    "STRAWHATMAINE",
    "SUB2CAPTAINMAUI",
    "SUB2DAIGROCK",
    "SUB2FER999",
    "SUB2NOOBMASTER123",
    "SUB2UNCLEKIZARU",
    "TANTAIGAMING",
    "THEGREATACE",
    "WildDares",
    "BossBuild",
    "GetPranked",
    "FIGHT4FRUIT",
    "EARN_FRUITS"
}

local ListSeaZone = {"Lv 1", "Lv 2", "Lv 3", "Lv 4", "Lv 5", "Lv 6", "Lv Infinite"}

local RenMon = {"Snow Lurker", "Arctic Warrior", "Hidden Key", "Awakened Ice Admiral"}
local CursedTables = {
    ["Mob"] = "Mythological Pirate",
    ["Mob2"] = "Cursed Skeleton",
    "Hell's Messenger",
    ["Mob3"] = "Cursed Skeleton",
    "Heaven's Guardian"
}
local Past = {"Part", "SpawnLocation", "Terrain", "WedgePart", "MeshPart"}
local BartMon = {"Swan Pirate", "Jeremy"}
local CitizenTable = {"Forest Pirate", "Captain Elephant"}
local Human_v3_Mob = {"Fajita", "Jeremy", "Diamond"}
local AllBoats = {"Beast Hunter", "Lantern", "Guardian", "Grand Brigade", "Dinghy", "Sloop", "The Sentinel"}
local mastery1 = {"Cookie Crafter"}
local mastery2 = {"Reborn Skeleton"}

PosMsList = {
    ["Pirate Millionaire"] = CFrame.new(-712.8272705078125, 98.5770492553711, 5711.9541015625),
    ["Pistol Billionaire"] = CFrame.new(-723.4331665039062, 147.42906188964844, 5931.9931640625),
    ["Dragon Crew Warrior"] = CFrame.new(7021.50439453125, 55.76270294189453, -730.1290893554688),
    ["Dragon Crew Archer"] = CFrame.new(6625, 378, 244),
    ["Female Islander"] = CFrame.new(4692.7939453125, 797.9766845703125, 858.8480224609375),
    ["Venomous Assailant"] = CFrame.new(4902, 670, 39),
    ["Marine Commodore"] = CFrame.new(2401, 123, -7589),
    ["Marine Rear Admiral"] = CFrame.new(3588, 229, -7085),
    ["Fishman Raider"] = CFrame.new(-10941, 332, -8760),
    ["Fishman Captain"] = CFrame.new(-11035, 332, -9087),
    ["Forest Pirate"] = CFrame.new(-13446, 413, -7760),
    ["Mythological Pirate"] = CFrame.new(-13510, 584, -6987),
    ["Jungle Pirate"] = CFrame.new(-11778, 426, -10592),
    ["Musketeer Pirate"] = CFrame.new(-13282, 496, -9565),
    ["Reborn Skeleton"] = CFrame.new(-8764, 142, 5963),
    ["Living Zombie"] = CFrame.new(-10227, 421, 6161),
    ["Demonic Soul"] = CFrame.new(-9579, 6, 6194),
    ["Posessed Mummy"] = CFrame.new(-9579, 6, 6194),
    ["Peanut Scout"] = CFrame.new(-1993, 187, -10103),
    ["Peanut President"] = CFrame.new(-2215, 159, -10474),
    ["Ice Cream Chef"] = CFrame.new(-877, 118, -11032),
    ["Ice Cream Commander"] = CFrame.new(-877, 118, -11032),
    ["Cookie Crafter"] = CFrame.new(-2021, 38, -12028),
    ["Cake Guard"] = CFrame.new(-2024, 38, -12026),
    ["Baking Staff"] = CFrame.new(-1932, 38, -12848),
    ["Head Baker"] = CFrame.new(-1932, 38, -12848),
    ["Cocoa Warrior"] = CFrame.new(95, 73, -12309),
    ["Chocolate Bar Battler"] = CFrame.new(647, 42, -12401),
    ["Sweet Thief"] = CFrame.new(116, 36, -12478),
    ["Candy Rebel"] = CFrame.new(47, 61, -12889),
    ["Ghost"] = CFrame.new(5251, 5, 1111)
}

-- Hàm EquipWeapon
EquipWeapon = function(text)
    if not text then return end
    if plr.Backpack:FindFirstChild(text) then
        plr.Character.Humanoid:EquipTool(plr.Backpack:FindFirstChild(text))
    end
end

weaponSc = function(weapon)
    for __in, v in pairs(plr.Backpack:GetChildren()) do
        if v:IsA("Tool") then
            if v.ToolTip == weapon then 
                EquipWeapon(v.Name) 
            end
        end
    end
end

-- Hook các hàm
hookfunction(require(game:GetService("ReplicatedStorage").Effect.Container.Death), function() end)
hookfunction(require(game:GetService("ReplicatedStorage"):WaitForChild("GuideModule")).ChangeDisplayedNPC, function() end)
hookfunction(error, function() end)
hookfunction(warn, function() end)

-- Xóa Rocks
Rock = workspace:FindFirstChild("Rocks")
if Rock then 
    Rock:Destroy()
end

-- Tối ưu lighting
gay = (function()
    local lightingLayers = Lighting:FindFirstChild("LightingLayers")
    if lightingLayers and Lighting then
        local darkFog = lightingLayers:FindFirstChild("DarkFog")
        if darkFog then 
            darkFog:Destroy() 
        end
    end
    
    Water = workspace._WorldOrigin["Foam;"]
    if Water and workspace._WorldOrigin["Foam;"] then 
        Water:Destroy() 
    end        
end)()

-- Attack class
Attack = {}
Attack.__index = Attack

Attack.Alive = function(model) 
    if not model then return end 
    Humanoid = model:FindFirstChild("Humanoid")
    return Humanoid and Humanoid.Health > 0 
end

Attack.Pos = function(model, dist) 
    return (Root.Position - model.Position).Magnitude <= dist 
end

Attack.Dist = function(model, dist) 
    return (Root.Position - model:FindFirstChild("HumanoidRootPart").Position).Magnitude <= dist 
end

Attack.DistH = function(model, dist) 
    return (Root.Position - model:FindFirstChild("HumanoidRootPart").Position).Magnitude > dist 
end

Attack.Kill = function(model, Succes)
    if model and Succes then
        if not model:GetAttribute("Locked") then 
            model:SetAttribute("Locked", model.HumanoidRootPart.CFrame) 
        end
        PosMon = model:GetAttribute("Locked").Position
        BringEnemy()
        EquipWeapon(_G.SelectWeapon)
        Equipped = game.Players.LocalPlayer.Character:FindFirstChildOfClass("Tool")
        ToolTip = Equipped.ToolTip
        
        if ToolTip == "Blox Fruit" then 
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,10,0) * CFrame.Angles(0,math.rad(90),0)) 
        else 
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,30,0) * CFrame.Angles(0,math.rad(180),0))
        end
        
        if RandomCFrame then 
            wait(.5)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0, 30, 25)) 
            wait(.5)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(25, 30, 0)) 
            wait(.5)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(-25, 30 ,0)) 
            wait(.5)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0, 30, 25)) 
            wait(.5)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(-25, 30, 0))
        end
    end
end

Attack.Kill2 = function(model, Succes)
    if model and Succes then
        if not model:GetAttribute("Locked") then 
            model:SetAttribute("Locked", model.HumanoidRootPart.CFrame) 
        end
        PosMon = model:GetAttribute("Locked").Position
        BringEnemy()
        EquipWeapon(_G.SelectWeapon)
        Equipped = game.Players.LocalPlayer.Character:FindFirstChildOfClass("Tool")
        ToolTip = Equipped.ToolTip
        
        if ToolTip == "Blox Fruit" then 
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,10,0) * CFrame.Angles(0,math.rad(90),0)) 
        else 
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,30,8) * CFrame.Angles(0,math.rad(180),0))
        end
        
        if RandomCFrame then 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0, 30, 25)) 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(25, 30, 0)) 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(-25, 30 ,0)) 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0, 30, 25)) 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(-25, 30, 0))
        end
    end
end

Attack.KillSea = function(model, Succes)
    if model and Succes then
        if not model:GetAttribute("Locked") then 
            model:SetAttribute("Locked", model.HumanoidRootPart.CFrame) 
        end
        PosMon = model:GetAttribute("Locked").Position
        BringEnemy()
        EquipWeapon(_G.SelectWeapon)
        Equipped = game.Players.LocalPlayer.Character:FindFirstChildOfClass("Tool")
        ToolTip = Equipped.ToolTip
        
        if ToolTip == "Blox Fruit" then 
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,10,0) * CFrame.Angles(0,math.rad(90),0)) 
        else 
            notween(model.HumanoidRootPart.CFrame * CFrame.new(0,50,8)) 
            wait(.85)
            notween(model.HumanoidRootPart.CFrame * CFrame.new(0,400,0)) 
            wait(1)
        end
    end
end

Attack.Sword = function(model, Succes)
    if model and Succes then
        if not model:GetAttribute("Locked") then 
            model:SetAttribute("Locked", model.HumanoidRootPart.CFrame) 
        end
        PosMon = model:GetAttribute("Locked").Position
        BringEnemy()
        weaponSc("Sword")
        _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,30,0))
        
        if RandomCFrame then 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0, 30, 25)) 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(25, 30, 0)) 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(-25, 30 ,0)) 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0, 30, 25)) 
            wait(0.1)
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(-25, 30, 0))
        end
    end
end

Attack.Mas = function(model, Succes)
    if model and Succes then
        if not model:GetAttribute("Locked") then 
            model:SetAttribute("Locked", model.HumanoidRootPart.CFrame) 
        end
        PosMon = model:GetAttribute("Locked").Position
        BringEnemy()
        
        if model.Humanoid.Health <= HealthM then
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,20,0))
            Useskills("Blox Fruit","Z")
            Useskills("Blox Fruit","X")
            Useskills("Blox Fruit","C")
        else
            weaponSc("Melee")
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,30,0))
        end
    end
end

Attack.Masgun = function(model, Succes)
    if model and Succes then
        if not model:GetAttribute("Locked") then 
            model:SetAttribute("Locked", model.HumanoidRootPart.CFrame) 
        end
        PosMon = model:GetAttribute("Locked").Position
        BringEnemy()
        
        if model.Humanoid.Health <= HealthM then
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,35,8))
            Useskills("Gun","Z")
            Useskills("Gun","X")
        else
            weaponSc("Melee")
            _tp(model.HumanoidRootPart.CFrame * CFrame.new(0,30,0))
        end
    end
end

-- Hàm stats settings
statsSetings = function(Num, value)
    if Num == "Melee" then
        if plr.Data.Points.Value ~= 0 then
            replicated.Remotes.CommF_:InvokeServer("AddPoint","Melee",value)
        end
    elseif Num == "Defense" then
        if plr.Data.Points.Value ~= 0 then
            replicated.Remotes.CommF_:InvokeServer("AddPoint","Defense",value)
        end
    elseif Num == "Sword" then
        if plr.Data.Points.Value ~= 0 then
            replicated.Remotes.CommF_:InvokeServer("AddPoint","Sword",value)
        end
    elseif Num == "Gun" then
        if plr.Data.Points.Value ~= 0 then
            replicated.Remotes.CommF_:InvokeServer("AddPoint","Gun",value)
        end
    elseif Num == "Devil" then
        if plr.Data.Points.Value ~= 0 then
            replicated.Remotes.CommF_:InvokeServer("AddPoint","Demon Fruit",value)
        end
    end
end

-- Hàm BringEnemy
BringEnemy = function()
    if not _B then return end
    for _,v in pairs(workspace.Enemies:GetChildren()) do
        if v:FindFirstChild("Humanoid") and v.Humanoid.Health > 0 then
            if (v.PrimaryPart.Position - PosMon).Magnitude <= 300 then
                v.PrimaryPart.CFrame = CFrame.new(PosMon)
                v.PrimaryPart.CanCollide = true
                v:FindFirstChild("Humanoid").WalkSpeed = 0
                v:FindFirstChild("Humanoid").JumpPower = 0
                if v.Humanoid:FindFirstChild("Animator") then 
                    v.Humanoid.Animat
