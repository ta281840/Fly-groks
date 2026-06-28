-- =============================================
-- Fly Script MOBILE para Delta Executor
-- Botón para abrir/cerrar menú
-- =============================================

local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")

local flying = false
local speed = 50
local bv, bg

local UIS = game:GetService("UserInputService")

local function startFly()
    if flying then return end
    flying = true
    
    bv = Instance.new("BodyVelocity")
    bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
    bv.Velocity = Vector3.new(0, 0, 0)
    bv.Parent = rootPart
    
    bg = Instance.new("BodyGyro")
    bg.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
    bg.P = 12500
    bg.Parent = rootPart
    
    humanoid.PlatformStand = true
end

local function stopFly()
    if not flying then return end
    flying = false
    if bv then bv:Destroy() end
    if bg then bg:Destroy() end
    if humanoid then humanoid.PlatformStand = false end
end

-- =================== GUI PARA CELULAR ===================

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "DeltaMobileFly"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Botón flotante principal (siempre visible)
local toggleButton = Instance.new("TextButton")
toggleButton.Size = UDim2.new(0, 70, 0, 70)
toggleButton.Position = UDim2.new(0, 20, 1, -90)
toggleButton.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
toggleButton.Text = "⚙️"
toggleButton.TextScaled = true
toggleButton.TextColor3 = Color3.new(1,1,1)
toggleButton.BorderSizePixel = 0
toggleButton.Parent = screenGui

-- Marco del menú (se abre y cierra)
local menuFrame = Instance.new("Frame")
menuFrame.Size = UDim2.new(0, 250, 0, 220)
menuFrame.Position = UDim2.new(0.5, -125, 0.5, -110)
menuFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
menuFrame.BorderSizePixel = 0
menuFrame.Visible = false
menuFrame.Parent = screenGui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
title.Text = "Fly Mobile"
title.TextColor3 = Color3.new(1,1,1)
title.TextScaled = true
title.Parent = menuFrame

local flyButton = Instance.new("TextButton")
flyButton.Size = UDim2.new(0.9, 0, 0, 50)
flyButton.Position = UDim2.new(0.05, 0, 0.25, 0)
flyButton.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
flyButton.Text = "Activar Vuelo"
flyButton.TextColor3 = Color3.new(1,1,1)
flyButton.TextScaled = true
flyButton.Parent = menuFrame

local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(0.9, 0, 0, 30)
speedLabel.Position = UDim2.new(0.05, 0, 0.55, 0)
speedLabel.BackgroundTransparency = 1
speedLabel.Text = "Velocidad: " .. speed
speedLabel.TextColor3 = Color3.new(1,1,1)
speedLabel.TextScaled = true
speedLabel.Parent = menuFrame

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0.9, 0, 0, 40)
closeBtn.Position = UDim2.new(0.05, 0, 0.75, 0)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
closeBtn.Text = "Cerrar Menú"
closeBtn.TextColor3 = Color3.new(1,1,1)
closeBtn.TextScaled = true
closeBtn.Parent = menuFrame

-- Funcionalidad del botón flotante
local menuOpen = false

toggleButton.MouseButton1Click:Connect(function()
    menuOpen = not menuOpen
    menuFrame.Visible = menuOpen
end)

-- Botón de volar dentro del menú
flyButton.MouseButton1Click:Connect(function()
    if flying then
        stopFly()
        flyButton.Text = "Activar Vuelo"
        flyButton.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
    else
        startFly()
        flyButton.Text = "Desactivar Vuelo"
        flyButton.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
    end
end)

-- Cerrar menú
closeBtn.MouseButton1Click:Connect(function()
    menuOpen = false
    menuFrame.Visible = false
end)

-- Cambiar velocidad (tocando + y -)
local plusBtn = Instance.new("TextButton")
plusBtn.Size = UDim2.new(0.4, 0, 0, 40)
plusBtn.Position = UDim2.new(0.05, 0, 0.45, 0)
plusBtn.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
plusBtn.Text = "+ Velocidad"
plusBtn.TextScaled = true
plusBtn.TextColor3 = Color3.new(1,1,1)
plusBtn.Parent = menuFrame

local minusBtn = Instance.new("TextButton")
minusBtn.Size = UDim2.new(0.4, 0, 0, 40)
minusBtn.Position = UDim2.new(0.55, 0, 0.45, 0)
minusBtn.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
minusBtn.Text = "- Velocidad"
minusBtn.TextScaled = true
minusBtn.TextColor3 = Color3.new(1,1,1)
minusBtn.Parent = menuFrame

plusBtn.MouseButton1Click:Connect(function()
    speed = speed + 10
    speedLabel.Text = "Velocidad: " .. speed
end)

minusBtn.MouseButton1Click:Connect(function()
    speed = math.max(10, speed - 10)
    speedLabel.Text = "Velocidad: " .. speed
end)

print("✅ Fly Script Mobile cargado correctamente!")

-- Vuelo continuo
spawn(function()
    while true do
        if flying and character and character.Parent then
            local cam = workspace.CurrentCamera
            local move = Vector3.new(0,0,0)
            
            -- En móvil se usa la dirección de la cámara principalmente
            -- (Puedes mejorar el control táctil después si quieres)
            
            bv.Velocity = cam.CFrame.LookVector * speed
            bg.CFrame = cam.CFrame
        end
        task.wait()
    end
end)
