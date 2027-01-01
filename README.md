-- Executar no Delta
-- ROLEPLAY JJS — Auto Polichinelo
-- Filtro: botão redondo + texto contendo "tap"

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local active = false
local lastClick = 0

local DEFAULT_MIN = 0.6
local DEFAULT_MAX = 0.9
local HARD_MIN = 0.3
local HARD_MAX = 1.0

local MIN_DELAY = DEFAULT_MIN
local MAX_DELAY = DEFAULT_MAX

local function fireButton(btn)
    local fired = false
    for _, conn in ipairs(getconnections(btn.MouseButton1Click) or {}) do
        pcall(function() conn:Fire() end)
        fired = true
    end
    if not fired then
        for _, conn in ipairs(getconnections(btn.Activated) or {}) do
            pcall(function() conn:Fire() end)
        end
    end
end

local function isRound(btn)
    local corner = btn:FindFirstChildOfClass("UICorner")
    if corner then
        local radius = corner.CornerRadius
        local minSide = math.min(btn.AbsoluteSize.X, btn.AbsoluteSize.Y)
        if radius.Scale >= 0.4 then return true end
        if radius.Offset >= minSide * 0.4 then return true end
    end
    if btn:IsA("ImageButton") then return true end
    return false
end

local function hasTapText(btn)
    local text = ""
    if btn:IsA("TextButton") then text = btn.Text end
    local label = btn:FindFirstChildWhichIsA("TextLabel")
    if label then text = text .. " " .. label.Text end
    return string.find(string.lower(text), "tap") ~= nil
end

local function isCandidate(btn)
    if not btn:IsA("GuiButton") then return false end
    if not btn.Visible then return false end
    if not isRound(btn) then return false end
    if not hasTapText(btn) then return false end
    return true
end

local function randomDelay()
    local lo = MIN_DELAY
    local hi = MAX_DELAY
    if hi > HARD_MAX then hi = HARD_MAX end
    if lo < HARD_MIN then lo = HARD_MIN end
    if lo >= hi then lo = math.max(HARD_MIN, hi - 0.01) end
    return lo + math.random() * (hi - lo)
end

local function scanAndClick()
    if not active then return end
    if tick() - lastClick < randomDelay() then return end

    for _, obj in ipairs(playerGui:GetDescendants()) do
        if isCandidate(obj) then
            if not obj:GetAttribute("AutoDone") then
                obj:SetAttribute("AutoDone", true)
                fireButton(obj)
                lastClick = tick()
                return
            end
        end
    end
end

-- GUI
local oldGui = playerGui:FindFirstChild("ROLEPLAYJJS_Gui")
if oldGui then oldGui:Destroy() end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ROLEPLAYJJS_Gui"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.IgnoreGuiInset = true
screenGui.DisplayOrder = 999
screenGui.Parent = playerGui

-- Cores
local NEON = Color3.fromRGB(255, 255, 255)
local BG_DARK = Color3.fromRGB(10, 10, 12)
local BG_PANEL = Color3.fromRGB(18, 18, 22)
local TEXT_WHITE = Color3.fromRGB(255, 255, 255)
local TEXT_GRAY = Color3.fromRGB(160, 160, 170)
local ACCENT_OFF = Color3.fromRGB(60, 60, 70)

-- Botão flutuante
local floatBtn = Instance.new("TextButton")
floatBtn.Name = "ROLEPLAYJJSFloatButton"
floatBtn.Size = UDim2.new(0, 50, 0, 50)
floatBtn.Position = UDim2.new(0, 20, 0, 300)
floatBtn.BackgroundColor3 = BG_DARK
floatBtn.Text = "JJS"
floatBtn.TextColor3 = TEXT_WHITE
floatBtn.Font = Enum.Font.GothamBold
floatBtn.TextSize = 14
floatBtn.AutoButtonColor = false
floatBtn.Active = true
floatBtn.Draggable = false
floatBtn.ZIndex = 1000
floatBtn.Parent = screenGui

local floatCorner = Instance.new("UICorner")
floatCorner.CornerRadius = UDim.new(1, 0)
floatCorner.Parent = floatBtn

local floatStroke = Instance.new("UIStroke")
floatStroke.Color = NEON
floatStroke.Thickness = 1.5
floatStroke.Transparency = 0.1
floatStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
floatStroke.Parent = floatBtn

local floatGlow = Instance.new("UIStroke")
floatGlow.Color = NEON
floatGlow.Thickness = 5
floatGlow.Transparency = 0.75
floatGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
floatGlow.Parent = floatBtn

-- Arrastar botão
local dragging = false
local dragStart = nil
local startPos = nil
local dragMoved = false

floatBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragMoved = false
        dragStart = input.Position
        startPos = floatBtn.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

floatBtn.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
    or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        if math.abs(delta.X) > 3 or math.abs(delta.Y) > 3 then
            dragMoved = true
        end
        floatBtn.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + delta.X,
            startPos.Y.Scale, startPos.Y.Offset + delta.Y
        )
    end
end)

-- Painel principal
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 260, 0, 280)
mainFrame.Position = UDim2.new(0, 20, 0, 20)
mainFrame.BackgroundColor3 = BG_DARK
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.ZIndex = 10
mainFrame.Visible = false
mainFrame.Parent = screenGui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 12)
mainCorner.Parent = mainFrame

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = NEON
mainStroke.Thickness = 1.5
mainStroke.Transparency = 0.2
mainStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
mainStroke.Parent = mainFrame

local mainGlow = Instance.new("UIStroke")
mainGlow.Color = NEON
mainGlow.Thickness = 4
mainGlow.Transparency = 0.85
mainGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
mainGlow.Parent = mainFrame

-- Cabeçalho
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 46)
header.BackgroundColor3 = BG_PANEL
header.BorderSizePixel = 0
header.ZIndex = 11
header.Parent = mainFrame

local headerCorner = Instance.new("UICorner")
headerCorner.CornerRadius = UDim.new(0, 12)
headerCorner.Parent = header

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -20, 1, 0)
title.Position = UDim2.new(0, 14, 0, 0)
title.BackgroundTransparency = 1
title.Text = "ROLEPLAY JJS"
title.TextColor3 = TEXT_WHITE
title.Font = Enum.Font.GothamBold
title.TextSize = 18
title.TextXAlignment = Enum.TextXAlignment.Left
title.ZIndex = 12
title.Parent = header

local subtitle = Instance.new("TextLabel")
subtitle.Size = UDim2.new(1, -100, 0, 14)
subtitle.Position = UDim2.new(0, 110, 0, 16)
subtitle.BackgroundTransparency = 1
subtitle.Text = "Auto Polichinelo"
subtitle.TextColor3 = TEXT_GRAY
subtitle.Font = Enum.Font.Gotham
subtitle.TextSize = 10
subtitle.TextXAlignment = Enum.TextXAlignment.Left
subtitle.ZIndex = 12
subtitle.Parent = header

local statusDot = Instance.new("Frame")
statusDot.Size = UDim2.new(0, 8, 0, 8)
statusDot.Position = UDim2.new(1, -60, 0.5, -4)
statusDot.BackgroundColor3 = ACCENT_OFF
statusDot.BorderSizePixel = 0
statusDot.ZIndex = 12
statusDot.Parent = header

local dotCorner = Instance.new("UICorner")
dotCorner.CornerRadius = UDim.new(1, 0)
dotCorner.Parent = statusDot

local dotStroke = Instance.new("UIStroke")
dotStroke.Color = NEON
dotStroke.Thickness = 1
dotStroke.Transparency = 0.3
dotStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
dotStroke.Parent = statusDot

local statusText = Instance.new("TextLabel")
statusText.Size = UDim2.new(0, 40, 0, 18)
statusText.Position = UDim2.new(1, -48, 0.5, -9)
statusText.BackgroundTransparency = 1
statusText.Text = "OFF"
statusText.TextColor3 = TEXT_GRAY
statusText.Font = Enum.Font.GothamBold
statusText.TextSize = 11
statusText.ZIndex = 12
statusText.Parent = header

local divider = Instance.new("Frame")
divider.Size = UDim2.new(1, -20, 0, 1)
divider.Position = UDim2.new(0, 10, 0, 46)
divider.BackgroundColor3 = NEON
divider.BackgroundTransparency = 0.5
divider.BorderSizePixel = 0
divider.ZIndex = 11
divider.Parent = mainFrame

-- Campos
local fieldsLabel = Instance.new("TextLabel")
fieldsLabel.Size = UDim2.new(1, -20, 0, 16)
fieldsLabel.Position = UDim2.new(0, 14, 0, 58)
fieldsLabel.BackgroundTransparency = 1
fieldsLabel.Text = "COOLDOWN"
fieldsLabel.TextColor3 = TEXT_GRAY
fieldsLabel.Font = Enum.Font.GothamBold
fieldsLabel.TextSize = 10
fieldsLabel.TextXAlignment = Enum.TextXAlignment.Left
fieldsLabel.ZIndex = 11
fieldsLabel.Parent = mainFrame

local minContainer = Instance.new("Frame")
minContainer.Size = UDim2.new(0.5, -18, 0, 40)
minContainer.Position = UDim2.new(0, 14, 0, 78)
minContainer.BackgroundColor3 = BG_PANEL
minContainer.BorderSizePixel = 0
minContainer.ZIndex = 11
minContainer.Parent = mainFrame

local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0, 8)
minCorner.Parent = minContainer

local minStroke = Instance.new("UIStroke")
minStroke.Color = NEON
minStroke.Thickness = 1
minStroke.Transparency = 0.6
minStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
minStroke.Parent = minContainer

local minLabel = Instance.new("TextLabel")
minLabel.Size = UDim2.new(1, -10, 0, 14)
minLabel.Position = UDim2.new(0, 8, 0, 4)
minLabel.BackgroundTransparency = 1
minLabel.Text = "MÍNIMO (s)"
minLabel.TextColor3 = TEXT_GRAY
minLabel.Font = Enum.Font.GothamBold
minLabel.TextSize = 9
minLabel.TextXAlignment = Enum.TextXAlignment.Left
minLabel.ZIndex = 12
minLabel.Parent = minContainer

local minBox = Instance.new("TextBox")
minBox.Size = UDim2.new(1, -16, 0, 18)
minBox.Position = UDim2.new(0, 8, 0, 18)
minBox.BackgroundTransparency = 1
minBox.Text = string.format("%.2f", DEFAULT_MIN)
minBox.TextColor3 = TEXT_WHITE
minBox.Font = Enum.Font.GothamBold
minBox.TextSize = 14
minBox.TextXAlignment = Enum.TextXAlignment.Left
minBox.ClearTextOnFocus = false
minBox.ZIndex = 12
minBox.Parent = minContainer

local maxContainer = Instance.new("Frame")
maxContainer.Size = UDim2.new(0.5, -18, 0, 40)
maxContainer.Position = UDim2.new(0.5, 4, 0, 78)
maxContainer.BackgroundColor3 = BG_PANEL
maxContainer.BorderSizePixel = 0
maxContainer.ZIndex = 11
maxContainer.Parent = mainFrame

local maxCorner = Instance.new("UICorner")
maxCorner.CornerRadius = UDim.new(0, 8)
maxCorner.Parent = maxContainer

local maxStroke = Instance.new("UIStroke")
maxStroke.Color = NEON
maxStroke.Thickness = 1
maxStroke.Transparency = 0.6
maxStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
maxStroke.Parent = maxContainer

local maxLabel = Instance.new("TextLabel")
maxLabel.Size = UDim2.new(1, -10, 0, 14)
maxLabel.Position = UDim2.new(0, 8, 0, 4)
maxLabel.BackgroundTransparency = 1
maxLabel.Text = "MÁXIMO (s)"
maxLabel.TextColor3 = TEXT_GRAY
maxLabel.Font = Enum.Font.GothamBold
maxLabel.TextSize = 9
maxLabel.TextXAlignment = Enum.TextXAlignment.Left
maxLabel.ZIndex = 12
maxLabel.Parent = maxContainer

local maxBox = Instance.new("TextBox")
maxBox.Size = UDim2.new(1, -16, 0, 18)
maxBox.Position = UDim2.new(0, 8, 0, 18)
maxBox.BackgroundTransparency = 1
maxBox.Text = string.format("%.2f", DEFAULT_MAX)
maxBox.TextColor3 = TEXT_WHITE
maxBox.Font = Enum.Font.GothamBold
maxBox.TextSize = 14
maxBox.TextXAlignment = Enum.TextXAlignment.Left
maxBox.ClearTextOnFocus = false
maxBox.ZIndex = 12
maxBox.Parent = maxContainer

local hint = Instance.new("TextLabel")
hint.Size = UDim2.new(1, -20, 0, 14)
hint.Position = UDim2.new(0, 14, 0, 124)
hint.BackgroundTransparency = 1
hint.Text = "Permitido: " .. HARD_MIN .. "s a " .. HARD_MAX .. "s"
hint.TextColor3 = TEXT_GRAY
hint.Font = Enum.Font.Gotham
hint.TextSize = 10
hint.TextXAlignment = Enum.TextXAlignment.Left
hint.ZIndex = 11
hint.Parent = mainFrame

-- Botão Iniciar/Parar
local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(1, -28, 0, 46)
toggleBtn.Position = UDim2.new(0, 14, 0, 150)
toggleBtn.BackgroundColor3 = BG_PANEL
toggleBtn.Text = "INICIAR"
toggleBtn.TextColor3 = TEXT_WHITE
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.TextSize = 16
toggleBtn.AutoButtonColor = false
toggleBtn.ZIndex = 11
toggleBtn.Parent = mainFrame

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 10)
toggleCorner.Parent = toggleBtn

local toggleStroke = Instance.new("UIStroke")
toggleStroke.Color = NEON
toggleStroke.Thickness = 1.5
toggleStroke.Transparency = 0.1
toggleStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
toggleStroke.Parent = toggleBtn

local toggleGlow = Instance.new("UIStroke")
toggleGlow.Color = NEON
toggleGlow.Thickness = 6
toggleGlow.Transparency = 0.8
toggleGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
toggleGlow.Parent = toggleBtn

-- Rodapé
local footer = Instance.new("TextLabel")
footer.Size = UDim2.new(1, -20, 0, 16)
footer.Position = UDim2.new(0, 10, 1, -30)
footer.BackgroundTransparency = 1
footer.Text = "ROLEPLAY JJS • v1.0"
footer.TextColor3 = TEXT_GRAY
footer.Font = Enum.Font.Gotham
footer.TextSize = 9
footer.ZIndex = 11
footer.Parent = mainFrame

-- Validação
local function readDelays()
    local lo = tonumber(minBox.Text)
    local hi = tonumber(maxBox.Text)

    if not lo or lo <= 0 then lo = DEFAULT_MIN end
    if lo < HARD_MIN then lo = HARD_MIN end

    if not hi or hi <= 0 then hi = DEFAULT_MAX end
    if hi > HARD_MAX then hi = HARD_MAX end

    if lo >= hi then
        lo = math.max(HARD_MIN, hi - 0.05)
    end

    MIN_DELAY = lo
    MAX_DELAY = hi

    minBox.Text = string.format("%.2f", lo)
    maxBox.Text = string.format("%.2f", hi)
end

minBox.FocusLost:Connect(readDelays)
maxBox.FocusLost:Connect(readDelays)

-- Atualização visual
local function updateUI()
    if active then
        toggleBtn.Text = "PARAR"
        toggleStroke.Transparency = 0
        toggleGlow.Transparency = 0.6
        statusDot.BackgroundColor3 = NEON
        statusText.Text = "ON"
        statusText.TextColor3 = TEXT_WHITE
        statusDot.Size = UDim2.new(0, 10, 0, 10)
        statusDot.Position = UDim2.new(1, -62, 0.5, -5)
        floatStroke.Transparency = 0
        floatGlow.Transparency = 0.4
    else
        toggleBtn.Text = "INICIAR"
        toggleStroke.Transparency = 0.1
        toggleGlow.Transparency = 0.8
        statusDot.BackgroundColor3 = ACCENT_OFF
        statusText.Text = "OFF"
        statusText.TextColor3 = TEXT_GRAY
        statusDot.Size = UDim2.new(0, 8, 0, 8)
        statusDot.Position = UDim2.new(1, -60, 0.5, -4)
        floatStroke.Transparency = 0.1
        floatGlow.Transparency = 0.75
    end
end

toggleBtn.MouseButton1Click:Connect(function()
    active = not active
    lastClick = 0
    if active then readDelays() end
    updateUI()
end)

-- Abrir/fechar pelo botão flutuante
floatBtn.MouseButton1Click:Connect(function()
    if dragMoved then return end
    mainFrame.Visible = not mainFrame.Visible
    floatBtn.Text = mainFrame.Visible and "×" or "JJS"
end)

-- Loop principal
task.spawn(function()
    while true do
        pcall(scanAndClick)
        task.wait(0.1)
    end
end)
