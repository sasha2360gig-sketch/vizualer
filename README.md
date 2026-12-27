# vizualer
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Stats = game:GetService("Stats")

local LocalPlayer = Players.LocalPlayer
local SPEED_THRESHOLD = 26 -- Порог срабатывания подсветки спид-глитча (обычный бег = 16)
local positionHistory = {}

local function getRealPing()
    local success, ping = pcall(function()
        return Stats.Network.ServerStatsItem["Data Ping"]:GetValue()
    end)
    return success and ping or 100
end

local function setupSpeedVisualizer(character)
    local rootPart = character:WaitForChild("HumanoidRootPart")

    -- Основной объект серверной позиции
    local serverBox = Instance.new("Part")
    serverBox.Name = "SpeedGlitchServerPos"
    serverBox.Size = Vector3.new(2, 5, 1)
    serverBox.Anchored = true
    serverBox.CanCollide = false
    serverBox.Transparency = 1
    serverBox.Parent = workspace

    -- Визуальная коробка
    local adornment = Instance.new("BoxHandleAdornment")
    adornment.Adornee = serverBox
    adornment.Size = serverBox.Size
    adornment.Color3 = Color3.fromRGB(0, 255, 170)
    adornment.Transparency = 0.45
    adornment.AlwaysOnTop = true
    adornment.ZIndex = 2
    adornment.Parent = serverBox

    -- Шлейф для отслеживания траектории рывка
    local att0 = Instance.new("Attachment", serverBox)
    att0.Position = Vector3.new(0, 2, 0)
    local att1 = Instance.new("Attachment", serverBox)
    att1.Position = Vector3.new(0, -2, 0)

    local trail = Instance.new("Trail")
    trail.Attachment0 = att0
    trail.Attachment1 = att1
    trail.Lifetime = 0.4
    trail.MinLength = 0.1
    trail.Transparency = NumberSequence.new(0.3, 1)
    trail.Color = ColorSequence.new(Color3.fromRGB(255, 50, 100))
    trail.Parent = serverBox

    -- Индикатор скорости над серверным боксом
    local billboard = Instance.new("BillboardGui")
    billboard.Adornee = serverBox
    billboard.Size = UDim2.new(0, 120, 0, 30)
    billboard.StudsOffset = Vector3.new(0, 3.5, 0)
    billboard.AlwaysOnTop = true
    billboard.Parent = serverBox

    local speedLabel = Instance.new("TextLabel")
    speedLabel.Size = UDim2.new(1, 0, 1, 0)
    speedLabel.BackgroundTransparency = 1
    speedLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    speedLabel.TextStrokeTransparency = 0.5
    speedLabel.Font = Enum.Font.Code
    speedLabel.TextSize = 14
    speedLabel.Text = "0 SPS"
    speedLabel.Parent = billboard

    table.clear(positionHistory)

    local connection
    connection = RunService.Heartbeat:Connect(function()
        if not character or not character.Parent or not rootPart.Parent then
            connection:Disconnect()
            serverBox:Destroy()
            return
        end

        local now = tick()
        -- Горизонтальная скорость (игнорируем падение/прыжок по Y)
        local vel = rootPart.AssemblyLinearVelocity
        local horizSpeed = Vector3.new(vel.X, 0, vel.Z).Magnitude

        table.insert(positionHistory, {
            cframe = rootPart.CFrame,
            speed = horizSpeed,
            time = now
        })

        local delaySeconds = getRealPing() / 1000
        local targetTime = now - delaySeconds

        for i = #positionHistory, 1, -1 do
            local entry = positionHistory[i]
            if entry.time <= targetTime then
                serverBox.CFrame = entry.cframe
                speedLabel.Text = string.format("%.1f SPS", entry.speed)

                -- Меняем цвет при активном спид-глитче
                if entry.speed >= SPEED_THRESHOLD then
                    adornment.Color3 = Color3.fromRGB(255, 50, 100)
                    trail.Enabled = true
                else
                    adornment.Color3 = Color3.fromRGB(0, 255, 170)
                    trail.Enabled = false
                end
                break
            end
        end

        while #positionHistory > 250 do
            table.remove(positionHistory, 1)
        end
    end)
end

if LocalPlayer.Character then
    setupSpeedVisualizer(LocalPlayer.Character)
end
LocalPlayer.CharacterAdded:Connect(setupSpeedVisualizer)
