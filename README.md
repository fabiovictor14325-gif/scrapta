-- LocalScript universal (StarterPlayerScripts)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local character, humanoid, rootPart

local speedEnabled = false
local speedValue = 0
local infJumpEnabled = false
local espEnabled = false

-- Atualizar personagem
local function updateCharacter()
    character = player.Character or player.CharacterAdded:Wait()
    humanoid = character:WaitForChild("Humanoid")
    rootPart = character:WaitForChild("HumanoidRootPart")
end
updateCharacter()
player.CharacterAdded:Connect(updateCharacter)

-- GUI
local screenGui = Instance.new("ScreenGui")
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Frame menu
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 220, 0, 300)
frame.Position = UDim2.new(0.3, 0, 0.3, 0)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.Active = true
frame.Parent = screenGui
frame.ClipsDescendants = true

local uiCorner = Instance.new("UICorner")
uiCorner.CornerRadius = UDim.new(0, 8)
uiCorner.Parent = frame

-- Botão fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0,30,0,30)
closeBtn.Position = UDim2.new(1,-35,0,5)
closeBtn.Text = "X"
closeBtn.BackgroundColor3 = Color3.fromRGB(200,0,0)
closeBtn.TextColor3 = Color3.fromRGB(255,255,255)
closeBtn.Parent = frame
local uiCorner2 = Instance.new("UICorner")
uiCorner2.CornerRadius = UDim.new(0,8)
uiCorner2.Parent = closeBtn

-- Botão reabrir (+)
local reopenBtn = Instance.new("TextButton")
reopenBtn.Size = UDim2.new(0,40,0,40)
reopenBtn.Position = UDim2.new(0.05,0,0.05,0)
reopenBtn.Text = "+"
reopenBtn.BackgroundColor3 = Color3.fromRGB(20,20,20)
reopenBtn.TextColor3 = Color3.fromRGB(255,255,255)
reopenBtn.Visible = false
reopenBtn.Parent = screenGui
local uiCorner3 = Instance.new("UICorner")
uiCorner3.CornerRadius = UDim.new(0,8)
uiCorner3.Parent = reopenBtn

-- Botões Speed
local toggleSpeed = Instance.new("TextButton")
toggleSpeed.Size = UDim2.new(0,180,0,30)
toggleSpeed.Position = UDim2.new(0,20,0,40)
toggleSpeed.Text = "Speed: OFF"
toggleSpeed.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleSpeed.TextColor3 = Color3.fromRGB(255,255,255)
toggleSpeed.Parent = frame

local addSpeed = Instance.new("TextButton")
addSpeed.Size = UDim2.new(0.5,-15,0,30)
addSpeed.Position = UDim2.new(0,20,0,80)
addSpeed.Text = "+50"
addSpeed.BackgroundColor3 = Color3.fromRGB(0,150,0)
addSpeed.TextColor3 = Color3.fromRGB(255,255,255)
addSpeed.Parent = frame

local subSpeed = Instance.new("TextButton")
subSpeed.Size = UDim2.new(0.5,-15,0,30)
subSpeed.Position = UDim2.new(0.5,5,0,80)
subSpeed.Text = "-50"
subSpeed.BackgroundColor3 = Color3.fromRGB(150,0,0)
subSpeed.TextColor3 = Color3.fromRGB(255,255,255)
subSpeed.Parent = frame

-- Infinite Jump
local toggleInfJump = Instance.new("TextButton")
toggleInfJump.Size = UDim2.new(0,180,0,30)
toggleInfJump.Position = UDim2.new(0,20,0,120)
toggleInfJump.Text = "Infinite Jump: OFF"
toggleInfJump.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleInfJump.TextColor3 = Color3.fromRGB(0,255,0)
toggleInfJump.Parent = frame

-- ESP
local toggleESP = Instance.new("TextButton")
toggleESP.Size = UDim2.new(0,180,0,30)
toggleESP.Position = UDim2.new(0,20,0,160)
toggleESP.Text = "ESP: OFF"
toggleESP.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleESP.TextColor3 = Color3.fromRGB(0,255,0)
toggleESP.Parent = frame

-- Kill Player
local killBtn = Instance.new("TextButton")
killBtn.Size = UDim2.new(0,180,0,30)
killBtn.Position = UDim2.new(0,20,0,200)
killBtn.Text = "Kill Player"
killBtn.BackgroundColor3 = Color3.fromRGB(150,0,150)
killBtn.TextColor3 = Color3.fromRGB(255,255,255)
killBtn.Parent = frame

-- Funções Speed
local function updateSpeed()
    if humanoid and speedEnabled then
        humanoid.WalkSpeed = speedValue
    else
        humanoid.WalkSpeed = 16
    end
    toggleSpeed.Text = "Speed: " .. (speedEnabled and tostring(speedValue) or "OFF")
end

toggleSpeed.MouseButton1Click:Connect(function()
    speedEnabled = not speedEnabled
    updateSpeed()
end)

addSpeed.MouseButton1Click:Connect(function()
    speedValue = math.clamp(speedValue + 50,0,500)
    updateSpeed()
end)

subSpeed.MouseButton1Click:Connect(function()
    speedValue = math.clamp(speedValue - 50,0,500)
    updateSpeed()
end)

-- Infinite Jump
toggleInfJump.MouseButton1Click:Connect(function()
    infJumpEnabled = not infJumpEnabled
    toggleInfJump.Text = "Infinite Jump: " .. (infJumpEnabled and "ON" or "OFF")
end)

UserInputService.JumpRequest:Connect(function()
    if infJumpEnabled and humanoid then
        humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

-- ESP
local espBoxes = {}
local function createESP(playerObj)
    if playerObj == player then return end
    local box = Instance.new("BoxHandleAdornment")
    box.Adornee = playerObj.Character and playerObj.Character:FindFirstChild("HumanoidRootPart")
    box.Size = Vector3.new(2,3,1)
    box.Color3 = Color3.fromRGB(0,255,0)
    box.Transparency = 0.5
    box.AlwaysOnTop = true
    box.Parent = workspace
    espBoxes[playerObj] = box

    -- Nome
    local nameBill = Instance.new("BillboardGui")
    nameBill.Adornee = playerObj.Character and playerObj.Character:FindFirstChild("Head")
    nameBill.Size = UDim2.new(0,100,0,20)
    nameBill.StudsOffset = Vector3.new(0,3,0)
    nameBill.AlwaysOnTop = true
    nameBill.Parent = playerObj.Character
    local txt = Instance.new("TextLabel")
    txt.BackgroundTransparency = 1
    txt.Size = UDim2.new(1,0,1,0)
    txt.Text = playerObj.Name
    txt.TextColor3 = Color3.fromRGB(0,255,0)
    txt.TextScaled = true
    txt.Parent = nameBill
end

local function removeESP()
    for plr, box in pairs(espBoxes) do
        if box then box:Destroy() end
        if plr.Character and plr.Character:FindFirstChildWhichIsA("BillboardGui") then
            for _, b in pairs(plr.Character:GetChildren()) do
                if b:IsA("BillboardGui") then b:Destroy() end
            end
        end
    end
    espBoxes = {}
end

toggleESP.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    toggleESP.Text = "ESP: " .. (espEnabled and "ON" or "OFF")
    if espEnabled then
        for _, plr in pairs(Players:GetPlayers()) do
            if plr.Character then createESP(plr) end
        end
    else
        removeESP()
    end
end)

Players.PlayerAdded:Connect(function(plr)
    plr.CharacterAdded:Connect(function()
        if espEnabled then
            createESP(plr)
        end
    end)
end)

-- Kill Player
killBtn.MouseButton1Click:Connect(function()
    local closest = nil
    local dist = math.huge
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
            local d = (plr.Character.HumanoidRootPart.Position - rootPart.Position).Magnitude
            if d < dist then
                dist = d
                closest = plr
            end
        end
    end
    if closest and closest.Character and closest.Character:FindFirstChild("Humanoid") then
        closest.Character.Humanoid.Health = 0
    end
end)

-- Fechar e abrir menu
closeBtn.MouseButton1Click:Connect(function()
    frame.Visible = false
    reopenBtn.Visible = true
end)

reopenBtn.MouseButton1Click:Connect(function()
    reopenBtn.Visible = false
    frame.Visible = true
    frame.Size = UDim2.new(0,0,0,0)
    TweenService:Create(frame,TweenInfo.new(0.3,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),{Size=UDim2.new(0,220,0,300)}):Play()
end)

-- Drag mobile + PC
local dragging = false
local dragInput, dragStart, startPos

local function updateDrag(input)
    local delta = input.Position - dragStart
    frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

local function updateDragMini(input)
    local delta = input.Position - dragStart
    reopenBtn.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

-- Frame drag
frame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton2 then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

frame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then dragInput = input end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input == dragInput or input.UserInputType == Enum.UserInputType.Touch) then
        updateDrag(input)
    end
    if dragging and input.UserInputType == Enum.UserInputType.MouseButton2 and input.UserInputState == Enum.UserInputState.End then
        dragging = false
    end
end)

-- Mini button drag
reopenBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton2 then
        dragging = true
        dragStart = input.Position
        startPos = reopenBtn.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

reopenBtn.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input == dragInput or input.UserInputType == Enum.UserInputType.Touch) then
        updateDragMini(input)
    end
end)-- LocalScript universal (StarterPlayerScripts)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local character, humanoid, rootPart

local speedEnabled = false
local speedValue = 0
local infJumpEnabled = false
local espEnabled = false

-- Atualizar personagem
local function updateCharacter()
    character = player.Character or player.CharacterAdded:Wait()
    humanoid = character:WaitForChild("Humanoid")
    rootPart = character:WaitForChild("HumanoidRootPart")
end
updateCharacter()
player.CharacterAdded:Connect(updateCharacter)

-- GUI
local screenGui = Instance.new("ScreenGui")
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Frame menu
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 220, 0, 300)
frame.Position = UDim2.new(0.3, 0, 0.3, 0)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.Active = true
frame.Parent = screenGui
frame.ClipsDescendants = true

local uiCorner = Instance.new("UICorner")
uiCorner.CornerRadius = UDim.new(0, 8)
uiCorner.Parent = frame

-- Botão fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0,30,0,30)
closeBtn.Position = UDim2.new(1,-35,0,5)
closeBtn.Text = "X"
closeBtn.BackgroundColor3 = Color3.fromRGB(200,0,0)
closeBtn.TextColor3 = Color3.fromRGB(255,255,255)
closeBtn.Parent = frame
local uiCorner2 = Instance.new("UICorner")
uiCorner2.CornerRadius = UDim.new(0,8)
uiCorner2.Parent = closeBtn

-- Botão reabrir (+)
local reopenBtn = Instance.new("TextButton")
reopenBtn.Size = UDim2.new(0,40,0,40)
reopenBtn.Position = UDim2.new(0.05,0,0.05,0)
reopenBtn.Text = "+"
reopenBtn.BackgroundColor3 = Color3.fromRGB(20,20,20)
reopenBtn.TextColor3 = Color3.fromRGB(255,255,255)
reopenBtn.Visible = false
reopenBtn.Parent = screenGui
local uiCorner3 = Instance.new("UICorner")
uiCorner3.CornerRadius = UDim.new(0,8)
uiCorner3.Parent = reopenBtn

-- Botões Speed
local toggleSpeed = Instance.new("TextButton")
toggleSpeed.Size = UDim2.new(0,180,0,30)
toggleSpeed.Position = UDim2.new(0,20,0,40)
toggleSpeed.Text = "Speed: OFF"
toggleSpeed.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleSpeed.TextColor3 = Color3.fromRGB(255,255,255)
toggleSpeed.Parent = frame

local addSpeed = Instance.new("TextButton")
addSpeed.Size = UDim2.new(0.5,-15,0,30)
addSpeed.Position = UDim2.new(0,20,0,80)
addSpeed.Text = "+50"
addSpeed.BackgroundColor3 = Color3.fromRGB(0,150,0)
addSpeed.TextColor3 = Color3.fromRGB(255,255,255)
addSpeed.Parent = frame

local subSpeed = Instance.new("TextButton")
subSpeed.Size = UDim2.new(0.5,-15,0,30)
subSpeed.Position = UDim2.new(0.5,5,0,80)
subSpeed.Text = "-50"
subSpeed.BackgroundColor3 = Color3.fromRGB(150,0,0)
subSpeed.TextColor3 = Color3.fromRGB(255,255,255)
subSpeed.Parent = frame

-- Infinite Jump
local toggleInfJump = Instance.new("TextButton")
toggleInfJump.Size = UDim2.new(0,180,0,30)
toggleInfJump.Position = UDim2.new(0,20,0,120)
toggleInfJump.Text = "Infinite Jump: OFF"
toggleInfJump.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleInfJump.TextColor3 = Color3.fromRGB(0,255,0)
toggleInfJump.Parent = frame

-- ESP
local toggleESP = Instance.new("TextButton")
toggleESP.Size = UDim2.new(0,180,0,30)
toggleESP.Position = UDim2.new(0,20,0,160)
toggleESP.Text = "ESP: OFF"
toggleESP.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleESP.TextColor3 = Color3.fromRGB(0,255,0)
toggleESP.Parent = frame

-- Kill Player
local killBtn = Instance.new("TextButton")
killBtn.Size = UDim2.new(0,180,0,30)
killBtn.Position = UDim2.new(0,20,0,200)
killBtn.Text = "Kill Player"
killBtn.BackgroundColor3 = Color3.fromRGB(150,0,150)
killBtn.TextColor3 = Color3.fromRGB(255,255,255)
killBtn.Parent = frame

-- Funções Speed
local function updateSpeed()
    if humanoid and speedEnabled then
        humanoid.WalkSpeed = speedValue
    else
        humanoid.WalkSpeed = 16
    end
    toggleSpeed.Text = "Speed: " .. (speedEnabled and tostring(speedValue) or "OFF")
end

toggleSpeed.MouseButton1Click:Connect(function()
    speedEnabled = not speedEnabled
    updateSpeed()
end)

addSpeed.MouseButton1Click:Connect(function()
    speedValue = math.clamp(speedValue + 50,0,500)
    updateSpeed()
end)

subSpeed.MouseButton1Click:Connect(function()
    speedValue = math.clamp(speedValue - 50,0,500)
    updateSpeed()
end)

-- Infinite Jump
toggleInfJump.MouseButton1Click:Connect(function()
    infJumpEnabled = not infJumpEnabled
    toggleInfJump.Text = "Infinite Jump: " .. (infJumpEnabled and "ON" or "OFF")
end)

UserInputService.JumpRequest:Connect(function()
    if infJumpEnabled and humanoid then
        humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

-- ESP
local espBoxes = {}
local function createESP(playerObj)
    if playerObj == player then return end
    local box = Instance.new("BoxHandleAdornment")
    box.Adornee = playerObj.Character and playerObj.Character:FindFirstChild("HumanoidRootPart")
    box.Size = Vector3.new(2,3,1)
    box.Color3 = Color3.fromRGB(0,255,0)
    box.Transparency = 0.5
    box.AlwaysOnTop = true
    box.Parent = workspace
    espBoxes[playerObj] = box

    -- Nome
    local nameBill = Instance.new("BillboardGui")
    nameBill.Adornee = playerObj.Character and playerObj.Character:FindFirstChild("Head")
    nameBill.Size = UDim2.new(0,100,0,20)
    nameBill.StudsOffset = Vector3.new(0,3,0)
    nameBill.AlwaysOnTop = true
    nameBill.Parent = playerObj.Character
    local txt = Instance.new("TextLabel")
    txt.BackgroundTransparency = 1
    txt.Size = UDim2.new(1,0,1,0)
    txt.Text = playerObj.Name
    txt.TextColor3 = Color3.fromRGB(0,255,0)
    txt.TextScaled = true
    txt.Parent = nameBill
end

local function removeESP()
    for plr, box in pairs(espBoxes) do
        if box then box:Destroy() end
        if plr.Character and plr.Character:FindFirstChildWhichIsA("BillboardGui") then
            for _, b in pairs(plr.Character:GetChildren()) do
                if b:IsA("BillboardGui") then b:Destroy() end
            end
        end
    end
    espBoxes = {}
end

toggleESP.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    toggleESP.Text = "ESP: " .. (espEnabled and "ON" or "OFF")
    if espEnabled then
        for _, plr in pairs(Players:GetPlayers()) do
            if plr.Character then createESP(plr) end
        end
    else
        removeESP()
    end
end)

Players.PlayerAdded:Connect(function(plr)
    plr.CharacterAdded:Connect(function()
        if espEnabled then
            createESP(plr)
        end
    end)
end)

-- Kill Player
killBtn.MouseButton1Click:Connect(function()
    local closest = nil
    local dist = math.huge
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
            local d = (plr.Character.HumanoidRootPart.Position - rootPart.Position).Magnitude
            if d < dist then
                dist = d
                closest = plr
            end
        end
    end
    if closest and closest.Character and closest.Character:FindFirstChild("Humanoid") then
        closest.Character.Humanoid.Health = 0
    end
end)

-- Fechar e abrir menu
closeBtn.MouseButton1Click:Connect(function()
    frame.Visible = false
    reopenBtn.Visible = true
end)

reopenBtn.MouseButton1Click:Connect(function()
    reopenBtn.Visible = false
    frame.Visible = true
    frame.Size = UDim2.new(0,0,0,0)
    TweenService:Create(frame,TweenInfo.new(0.3,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),{Size=UDim2.new(0,220,0,300)}):Play()
end)

-- Drag mobile + PC
local dragging = false
local dragInput, dragStart, startPos

local function updateDrag(input)
    local delta = input.Position - dragStart
    frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

local function updateDragMini(input)
    local delta = input.Position - dragStart
    reopenBtn.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

-- Frame drag
frame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton2 then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

frame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then dragInput = input end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input == dragInput or input.UserInputType == Enum.UserInputType.Touch) then
        updateDrag(input)
    end
    if dragging and input.UserInputType == Enum.UserInputType.MouseButton2 and input.UserInputState == Enum.UserInputState.End then
        dragging = false
    end
end)

-- Mini button drag
reopenBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton2 then
        dragging = true
        dragStart = input.Position
        startPos = reopenBtn.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

reopenBtn.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input == dragInput or input.UserInputType == Enum.UserInputType.Touch) then
        updateDragMini(input)
    end
end)-- LocalScript universal (StarterPlayerScripts)
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local character, humanoid, rootPart

local speedEnabled = false
local speedValue = 0
local infJumpEnabled = false
local espEnabled = false

-- Atualizar personagem
local function updateCharacter()
    character = player.Character or player.CharacterAdded:Wait()
    humanoid = character:WaitForChild("Humanoid")
    rootPart = character:WaitForChild("HumanoidRootPart")
end
updateCharacter()
player.CharacterAdded:Connect(updateCharacter)

-- GUI
local screenGui = Instance.new("ScreenGui")
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Frame menu
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 220, 0, 300)
frame.Position = UDim2.new(0.3, 0, 0.3, 0)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.Active = true
frame.Parent = screenGui
frame.ClipsDescendants = true

local uiCorner = Instance.new("UICorner")
uiCorner.CornerRadius = UDim.new(0, 8)
uiCorner.Parent = frame

-- Botão fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0,30,0,30)
closeBtn.Position = UDim2.new(1,-35,0,5)
closeBtn.Text = "X"
closeBtn.BackgroundColor3 = Color3.fromRGB(200,0,0)
closeBtn.TextColor3 = Color3.fromRGB(255,255,255)
closeBtn.Parent = frame
local uiCorner2 = Instance.new("UICorner")
uiCorner2.CornerRadius = UDim.new(0,8)
uiCorner2.Parent = closeBtn

-- Botão reabrir (+)
local reopenBtn = Instance.new("TextButton")
reopenBtn.Size = UDim2.new(0,40,0,40)
reopenBtn.Position = UDim2.new(0.05,0,0.05,0)
reopenBtn.Text = "+"
reopenBtn.BackgroundColor3 = Color3.fromRGB(20,20,20)
reopenBtn.TextColor3 = Color3.fromRGB(255,255,255)
reopenBtn.Visible = false
reopenBtn.Parent = screenGui
local uiCorner3 = Instance.new("UICorner")
uiCorner3.CornerRadius = UDim.new(0,8)
uiCorner3.Parent = reopenBtn

-- Botões Speed
local toggleSpeed = Instance.new("TextButton")
toggleSpeed.Size = UDim2.new(0,180,0,30)
toggleSpeed.Position = UDim2.new(0,20,0,40)
toggleSpeed.Text = "Speed: OFF"
toggleSpeed.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleSpeed.TextColor3 = Color3.fromRGB(255,255,255)
toggleSpeed.Parent = frame

local addSpeed = Instance.new("TextButton")
addSpeed.Size = UDim2.new(0.5,-15,0,30)
addSpeed.Position = UDim2.new(0,20,0,80)
addSpeed.Text = "+50"
addSpeed.BackgroundColor3 = Color3.fromRGB(0,150,0)
addSpeed.TextColor3 = Color3.fromRGB(255,255,255)
addSpeed.Parent = frame

local subSpeed = Instance.new("TextButton")
subSpeed.Size = UDim2.new(0.5,-15,0,30)
subSpeed.Position = UDim2.new(0.5,5,0,80)
subSpeed.Text = "-50"
subSpeed.BackgroundColor3 = Color3.fromRGB(150,0,0)
subSpeed.TextColor3 = Color3.fromRGB(255,255,255)
subSpeed.Parent = frame

-- Infinite Jump
local toggleInfJump = Instance.new("TextButton")
toggleInfJump.Size = UDim2.new(0,180,0,30)
toggleInfJump.Position = UDim2.new(0,20,0,120)
toggleInfJump.Text = "Infinite Jump: OFF"
toggleInfJump.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleInfJump.TextColor3 = Color3.fromRGB(0,255,0)
toggleInfJump.Parent = frame

-- ESP
local toggleESP = Instance.new("TextButton")
toggleESP.Size = UDim2.new(0,180,0,30)
toggleESP.Position = UDim2.new(0,20,0,160)
toggleESP.Text = "ESP: OFF"
toggleESP.BackgroundColor3 = Color3.fromRGB(50,50,50)
toggleESP.TextColor3 = Color3.fromRGB(0,255,0)
toggleESP.Parent = frame

-- Kill Player
local killBtn = Instance.new("TextButton")
killBtn.Size = UDim2.new(0,180,0,30)
killBtn.Position = UDim2.new(0,20,0,200)
killBtn.Text = "Kill Player"
killBtn.BackgroundColor3 = Color3.fromRGB(150,0,150)
killBtn.TextColor3 = Color3.fromRGB(255,255,255)
killBtn.Parent = frame

-- Funções Speed
local function updateSpeed()
    if humanoid and speedEnabled then
        humanoid.WalkSpeed = speedValue
    else
        humanoid.WalkSpeed = 16
    end
    toggleSpeed.Text = "Speed: " .. (speedEnabled and tostring(speedValue) or "OFF")
end

toggleSpeed.MouseButton1Click:Connect(function()
    speedEnabled = not speedEnabled
    updateSpeed()
end)

addSpeed.MouseButton1Click:Connect(function()
    speedValue = math.clamp(speedValue + 50,0,500)
    updateSpeed()
end)

subSpeed.MouseButton1Click:Connect(function()
    speedValue = math.clamp(speedValue - 50,0,500)
    updateSpeed()
end)

-- Infinite Jump
toggleInfJump.MouseButton1Click:Connect(function()
    infJumpEnabled = not infJumpEnabled
    toggleInfJump.Text = "Infinite Jump: " .. (infJumpEnabled and "ON" or "OFF")
end)

UserInputService.JumpRequest:Connect(function()
    if infJumpEnabled and humanoid then
        humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
    end
end)

-- ESP
local espBoxes = {}
local function createESP(playerObj)
    if playerObj == player then return end
    local box = Instance.new("BoxHandleAdornment")
    box.Adornee = playerObj.Character and playerObj.Character:FindFirstChild("HumanoidRootPart")
    box.Size = Vector3.new(2,3,1)
    box.Color3 = Color3.fromRGB(0,255,0)
    box.Transparency = 0.5
    box.AlwaysOnTop = true
    box.Parent = workspace
    espBoxes[playerObj] = box

    -- Nome
    local nameBill = Instance.new("BillboardGui")
    nameBill.Adornee = playerObj.Character and playerObj.Character:FindFirstChild("Head")
    nameBill.Size = UDim2.new(0,100,0,20)
    nameBill.StudsOffset = Vector3.new(0,3,0)
    nameBill.AlwaysOnTop = true
    nameBill.Parent = playerObj.Character
    local txt = Instance.new("TextLabel")
    txt.BackgroundTransparency = 1
    txt.Size = UDim2.new(1,0,1,0)
    txt.Text = playerObj.Name
    txt.TextColor3 = Color3.fromRGB(0,255,0)
    txt.TextScaled = true
    txt.Parent = nameBill
end

local function removeESP()
    for plr, box in pairs(espBoxes) do
        if box then box:Destroy() end
        if plr.Character and plr.Character:FindFirstChildWhichIsA("BillboardGui") then
            for _, b in pairs(plr.Character:GetChildren()) do
                if b:IsA("BillboardGui") then b:Destroy() end
            end
        end
    end
    espBoxes = {}
end

toggleESP.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    toggleESP.Text = "ESP: " .. (espEnabled and "ON" or "OFF")
    if espEnabled then
        for _, plr in pairs(Players:GetPlayers()) do
            if plr.Character then createESP(plr) end
        end
    else
        removeESP()
    end
end)

Players.PlayerAdded:Connect(function(plr)
    plr.CharacterAdded:Connect(function()
        if espEnabled then
            createESP(plr)
        end
    end)
end)

-- Kill Player
killBtn.MouseButton1Click:Connect(function()
    local closest = nil
    local dist = math.huge
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
            local d = (plr.Character.HumanoidRootPart.Position - rootPart.Position).Magnitude
            if d < dist then
                dist = d
                closest = plr
            end
        end
    end
    if closest and closest.Character and closest.Character:FindFirstChild("Humanoid") then
        closest.Character.Humanoid.Health = 0
    end
end)

-- Fechar e abrir menu
closeBtn.MouseButton1Click:Connect(function()
    frame.Visible = false
    reopenBtn.Visible = true
end)

reopenBtn.MouseButton1Click:Connect(function()
    reopenBtn.Visible = false
    frame.Visible = true
    frame.Size = UDim2.new(0,0,0,0)
    TweenService:Create(frame,TweenInfo.new(0.3,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),{Size=UDim2.new(0,220,0,300)}):Play()
end)

-- Drag mobile + PC
local dragging = false
local dragInput, dragStart, startPos

local function updateDrag(input)
    local delta = input.Position - dragStart
    frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

local function updateDragMini(input)
    local delta = input.Position - dragStart
    reopenBtn.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

-- Frame drag
frame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton2 then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

frame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then dragInput = input end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input == dragInput or input.UserInputType == Enum.UserInputType.Touch) then
        updateDrag(input)
    end
    if dragging and input.UserInputType == Enum.UserInputType.MouseButton2 and input.UserInputState == Enum.UserInputState.End then
        dragging = false
    end
end)

-- Mini button drag
reopenBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton2 then
        dragging = true
        dragStart = input.Position
        startPos = reopenBtn.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

reopenBtn.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input == dragInput or input.UserInputType == Enum.UserInputType.Touch) then
        updateDragMini(input)
    end
end)
