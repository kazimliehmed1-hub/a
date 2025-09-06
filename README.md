--// ★KROXY HACK Full ★ \\--

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

--// Screen GUI \\--
local screenGui = Instance.new("ScreenGui")
screenGui.ResetOnSpawn = false
screenGui.Parent = game.CoreGui

local toggleButton = Instance.new("TextButton")
toggleButton.Size = UDim2.new(0, 60, 0, 60)
toggleButton.Position = UDim2.new(0, 50, 0, 150)
toggleButton.BackgroundColor3 = Color3.fromRGB(255,255,255)
toggleButton.Text = "KROXY"
toggleButton.Font = Enum.Font.GothamBold
toggleButton.TextScaled = true
toggleButton.Parent = screenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(1,0)
UICorner.Parent = toggleButton

-- Drag Logic
local dragging, dragInput, dragStart, startPos
local function update(input)
    local delta = input.Position - dragStart
    toggleButton.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X,
                                      startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end
toggleButton.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = toggleButton.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)
toggleButton.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then update(input) end
end)

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 200, 0, 180)
mainFrame.Position = UDim2.new(0.5, -100, 0.5, -90)
mainFrame.BackgroundColor3 = Color3.fromRGB(20,20,20)
mainFrame.Visible = false
mainFrame.Parent = screenGui

local UICorner2 = Instance.new("UICorner")
UICorner2.CornerRadius = UDim.new(0,12)
UICorner2.Parent = mainFrame

local uiOpen = false
toggleButton.MouseButton1Click:Connect(function()
    uiOpen = not uiOpen
    mainFrame.Visible = uiOpen
end)

local function createToggle(parent, text, pos)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 160, 0, 40)
    btn.Position = UDim2.new(0, 20, 0, pos)
    btn.Text = text.." OFF"
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 18
    btn.BackgroundColor3 = Color3.fromRGB(50,50,50)
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.Parent = parent
    local uic = Instance.new("UICorner")
    uic.CornerRadius = UDim.new(0,8)
    uic.Parent = btn
    local state = false
    btn.MouseButton1Click:Connect(function()
        state = not state
        if state then
            btn.Text = text.." ON"
            btn.BackgroundColor3 = Color3.fromRGB(0,200,0)
        else
            btn.Text = text.." OFF"
            btn.BackgroundColor3 = Color3.fromRGB(50,50,50)
        end
    end)
    return btn, function() return state end
end

-- ESP Toggle
local espBtn, espEnabled = createToggle(mainFrame, "ESP", 20)

-- Inf Jump Toggle
local infBtn, infEnabled = createToggle(mainFrame, "InfJump", 70)

-- Inf Jump Logic
UserInputService.JumpRequest:Connect(function()
    if infEnabled() then
        humanoidRootPart.Velocity = Vector3.new(humanoidRootPart.Velocity.X, 50, humanoidRootPart.Velocity.Z)
    end
end)

-- ESP Logic
RunService.RenderStepped:Connect(function()
    if espEnabled() then
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                local root = plr.Character.HumanoidRootPart
                local billboard = root:FindFirstChild("ESP_Billboard")
                if not billboard then
                    billboard = Instance.new("BillboardGui")
                    billboard.Name = "ESP_Billboard"
                    billboard.Size = UDim2.new(0,100,0,50)
                    billboard.StudsOffset = Vector3.new(0,2,0)
                    billboard.AlwaysOnTop = true
                    billboard.Parent = root
                    local label = Instance.new("TextLabel")
                    label.Size = UDim2.new(1,0,1,0)
                    label.BackgroundTransparency = 1
                    label.TextColor3 = Color3.fromRGB(0,150,255) -- Göy Xray
                    label.TextStrokeTransparency = 0
                    label.Font = Enum.Font.GothamBold
                    label.TextScaled = true
                    label.Text = plr.Name
                    label.Parent = billboard
                end
            end
        end
    else
        for _, plr in pairs(Players:GetPlayers()) do
            if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                local root = plr.Character.HumanoidRootPart
                local billboard = root:FindFirstChild("ESP_Billboard")
                if billboard then
                    billboard:Destroy()
                end
            end
        end
    end
end)
