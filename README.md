local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
local Window = Library.CreateLib("C2", "DarkTheme")

-- // [1] ตั้งค่าระบบทั้งหมด //
local Settings = {
    -- Aimbot
    Aimbot = false,
    FOVSize = 0,
    ShowFOV = true,
    -- ESP
    EspEnabled = false,
    Tracers = false,
    -- Global
    MainColor = Color3.fromRGB(0, 255, 0)
}

-- สร้างวงกลม FOV (Aimbot)
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 2
FOVCircle.NumSides = 60
FOVCircle.Filled = false
FOVCircle.Transparency = 1
FOVCircle.Color = Settings.MainColor

-- // [2] สร้างหน้าเมนู (Tabs) //
local Tab1 = Window:NewTab("Movement")
local Tab2 = Window:NewTab("Combat & Visual")

-- // [3] หน้า Movement: วิ่งเร็ว / กระโดดสูง //
local MoveSection = Tab1:NewSection("Player Mod")

MoveSection:NewToggle("เปิดวิ่งเร็ว", "ปรับความเร็วเป็น 100", function(state)
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = state and 100 or 20
end)

MoveSection:NewSlider("ปรับความเร็ว (WalkSpeed)", "เลือกความเร็วที่ต้องการ", 1000, 16, function(s)
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = s
end)

local jumpEnabled = false
local jumpValue = 50
MoveSection:NewToggle("เปิดกระโดดสูง", "เปิดระบบกระโดดสูง", function(state)
    jumpEnabled = state
    local char = game.Players.LocalPlayer.Character
    if char and char:FindFirstChild("Humanoid") then
        char.Humanoid.JumpPower = state and jumpValue or 50
    end
end)

MoveSection:NewSlider("ปรับแรงกระโดด (JumpPower)", "เลือกความสูงที่ต้องการ", 1000, 50, function(v)
    jumpValue = v
    local char = game.Players.LocalPlayer.Character
    if jumpEnabled and char and char:FindFirstChild("Humanoid") then
        char.Humanoid.JumpPower = v
    end
end)

MoveSection:NewKeybind("ปิด/เปิดเมนู (F)", "ซ่อนหน้าต่างสคริปต์", Enum.KeyCode.F, function()
    Library:ToggleUI()
end)

-- // [4] หน้า Combat & Visual: ล็อคหัว / ESP //
local CombatSection = Tab2:NewSection("Aimbot (ล็อคหัว)")

CombatSection:NewToggle("เปิดระบบล็อคหัว", "ดึงเป้าไปที่หัวศัตรูอัตโนมัติ", function(state)
    Settings.Aimbot = state
end)

CombatSection:NewToggle("แสดงวงกลมล็อค", "เปิด/ปิด วงกลม FOV", function(state)
    Settings.ShowFOV = state
end)

CombatSection:NewSlider("ปรับระยะล็อค (FOV)", "ขนาดวงกลมการล็อค", 500, 10, function(v)
    Settings.FOVSize = v
end)

local VisualSection = Tab2:NewSection("Visuals (ESP)")

VisualSection:NewToggle("เปิดระบบ ESP (Box/Name)", "แสดงกรอบและชื่อ", function(state)
    Settings.EspEnabled = state
end)

VisualSection:NewToggle("เปิดเส้น (Tracers)", "เส้นลากจากล่างจอ", function(state)
    Settings.Tracers = state
end)

VisualSection:NewColorPicker("ปรับสีระบบ", "เปลี่ยนสีทุกอย่างในสคริปต์", Settings.MainColor, function(color)
    Settings.MainColor = color
    FOVCircle.Color = color
end)

-- // [5] ระบบ Logic การทำงานทั้งหมด //
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LocalPlayer = game.Players.LocalPlayer

-- ฟังก์ชันสร้าง ESP ให้ผู้เล่น
local function CreateESP(Player)
    local Box = Drawing.new("Square")
    local Tracer = Drawing.new("Line")
    local NameTag = Instance.new("BillboardGui")
    local NameLabel = Instance.new("TextLabel")

    NameTag.Name = "ESP_Name"
    NameTag.Size = UDim2.new(0, 200, 0, 50)
    NameTag.AlwaysOnTop = true
    NameTag.ExtentsOffset = Vector3.new(0, 3, 0)
    NameLabel.Parent = NameTag
    NameLabel.BackgroundTransparency = 1
    NameLabel.Size = UDim2.new(1, 0, 1, 0)
    NameLabel.TextSize = 14
    NameLabel.Font = Enum.Font.SourceSansBold
    NameLabel.TextStrokeTransparency = 0

    RunService.RenderStepped:Connect(function()
        if Settings.EspEnabled and Player.Character and Player.Character:FindFirstChild("HumanoidRootPart") and Player.Character.Humanoid.Health > 0 then
            local Root = Player.Character.HumanoidRootPart
            local Pos, OnScreen = Camera:WorldToViewportPoint(Root.Position)
            
            if OnScreen then
                local Size = (Camera:WorldToViewportPoint(Root.Position - Vector3.new(0, 3, 0)).Y - Camera:WorldToViewportPoint(Root.Position + Vector3.new(0, 2.6, 0)).Y)
                Box.Visible = true
                Box.Size = Vector2.new(Size * 1.5, Size)
                Box.Position = Vector2.new(Pos.X - Box.Size.X / 2, Pos.Y - Box.Size.Y / 2)
                Box.Color = Settings.MainColor

                NameTag.Parent = Root
                NameLabel.Text = Player.Name
                NameLabel.TextColor3 = Settings.MainColor
                NameTag.Enabled = true

                if Settings.Tracers then
                    Tracer.Visible = true
                    Tracer.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
                    Tracer.To = Vector2.new(Pos.X, Pos.Y + (Size/2))
                    Tracer.Color = Settings.MainColor
                else Tracer.Visible = false end
            else Box.Visible = false; NameTag.Enabled = false; Tracer.Visible = false end
        else Box.Visible = false; NameTag.Enabled = false; Tracer.Visible = false end
    end)
end

-- ระบบวนลูปการทำงานหลัก (Aimbot)
RunService.RenderStepped:Connect(function()
    FOVCircle.Visible = Settings.ShowFOV
    FOVCircle.Radius = Settings.FOVSize
    FOVCircle.Position = UserInputService:GetMouseLocation()

    if Settings.Aimbot then
        local Target = nil
        local Dist = Settings.FOVSize
        for _, v in pairs(game.Players:GetPlayers()) do
            if v ~= LocalPlayer and v.Character and v.Character:FindFirstChild("Head") and v.Character.Humanoid.Health > 0 then
                local Pos, OnScreen = Camera:WorldToViewportPoint(v.Character.Head.Position)
                if OnScreen then
                    local Mag = (Vector2.new(Pos.X, Pos.Y) - UserInputService:GetMouseLocation()).Magnitude
                    if Mag < Dist then Target = v; Dist = Mag end
                end
            end
        end
        if Target then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, Target.Character.Head.Position)
        end
    end
end)

-- รัน ESP
for _, v in pairs(game.Players:GetPlayers()) do if v ~= LocalPlayer then CreateESP(v) end end
game.Players.PlayerAdded:Connect(function(v) if v ~= LocalPlayer then CreateESP(v) end end)
