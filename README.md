local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local camera = workspace.CurrentCamera

local LOCK_KEY = Enum.KeyCode.RightShift -- Tecla da trava de Shift
local MIN_SPEED = 1
local MAX_SPEED = 100
local DEFAULT_SPEED = 16

local MIN_FLY_SPEED = 1
local MAX_FLY_SPEED = 500
local DEFAULT_FLY_SPEED = 50

local FLING_COOLDOWN = 0.6

local isDestroyed = false
local isMinimized = false
local isLocked = false
local currentSpeed = DEFAULT_SPEED
local currentFlySpeed = DEFAULT_FLY_SPEED
local espEnabled = false
local showEspNames = true
local touchFlingEnabled = false
local flyEnabled = false

local espObjects = {} -- [Player] = { highlight = Highlight, billboard = BillboardGui }
local playerConnections = {} -- [Player] = { RBXScriptConnection, ... }
local flingCooldowns = {} -- [Instance] = number (os.clock)

local tpTargets = {}
local selectedTpIndex = 1

local NORMAL_SIZE = UDim2.new(0, 480, 0, 320)
local MINIMIZED_SIZE = UDim2.new(0, 480, 0, 40)

-- 1. ScreenGui principal
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "BlackHub"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- 2. Janela Principal (Frame)
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = NORMAL_SIZE
mainFrame.Position = UDim2.new(0.5, -240, 0.5, -160)
mainFrame.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
mainFrame.BackgroundTransparency = 0
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Visible = false
mainFrame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = mainFrame

local uiScale = Instance.new("UIScale")
uiScale.Scale = 0.75
uiScale.Parent = mainFrame

-- 3. Barra Superior (Topbar)
local topBar = Instance.new("Frame")
topBar.Name = "TopBar"
topBar.Size = UDim2.new(1, 0, 0, 40)
topBar.BackgroundColor3 = Color3.fromRGB(12, 12, 15)
topBar.BackgroundTransparency = 0
topBar.BorderSizePixel = 0
topBar.Parent = mainFrame

local topCorner = Instance.new("UICorner")
topCorner.CornerRadius = UDim.new(0, 10)
topCorner.Parent = topBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -110, 1, 0)
title.Position = UDim2.new(0, 15, 0, 0)
title.BackgroundTransparency = 1
title.Text = "BLACK HUB"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = topBar

local function updateTitle()
	if isDestroyed then return end
	title.Text = isLocked and "BLACK HUB [TRAVADO]" or "BLACK HUB"
end

-- 4. Botões da barra superior: Minimizar (-) e Excluir (Del)
local function createTopButton(text, offsetX, bgColor)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 30, 0, 30)
	btn.Position = UDim2.new(1, offsetX, 0, 5)
	btn.BackgroundColor3 = bgColor
	btn.Text = text
	btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	btn.Font = Enum.Font.GothamBold
	btn.TextSize = 14
	btn.Parent = topBar

	local btnCorner = Instance.new("UICorner")
	btnCorner.CornerRadius = UDim.new(0, 6)
	btnCorner.Parent = btn

	return btn
end

local minBtn = createTopButton("-", -70, Color3.fromRGB(60, 60, 75))
local destroyBtn = createTopButton("Del", -35, Color3.fromRGB(200, 50, 50))

-- 5. Botão flutuante para reabrir
local openBtn = Instance.new("TextButton")
openBtn.Name = "OpenButton"
openBtn.Size = UDim2.new(0, 110, 0, 34)
openBtn.Position = UDim2.new(0, 16, 0.5, -17)
openBtn.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
openBtn.Text = "Black Hub"
openBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
openBtn.Font = Enum.Font.GothamBold
openBtn.TextSize = 13
openBtn.Parent = screenGui

local openCorner = Instance.new("UICorner")
openCorner.CornerRadius = UDim.new(0, 8)
openCorner.Parent = openBtn

-- 6. Barra de seleção de fundo (Preto / Branco / Transparente)
local themeLabel = Instance.new("TextLabel")
themeLabel.Size = UDim2.new(1, -20, 0, 20)
themeLabel.Position = UDim2.new(0, 10, 0, 46)
themeLabel.BackgroundTransparency = 1
themeLabel.Text = "Fundo do painel:"
themeLabel.TextColor3 = Color3.fromRGB(200, 200, 210)
themeLabel.Font = Enum.Font.GothamSemibold
themeLabel.TextSize = 12
themeLabel.TextXAlignment = Enum.TextXAlignment.Left
themeLabel.Parent = mainFrame

local themeBar = Instance.new("Frame")
themeBar.Size = UDim2.new(1, -20, 0, 32)
themeBar.Position = UDim2.new(0, 10, 0, 68)
themeBar.BackgroundTransparency = 1
themeBar.Parent = mainFrame

local themeLayout = Instance.new("UIListLayout")
themeLayout.FillDirection = Enum.FillDirection.Horizontal
themeLayout.Padding = UDim.new(0, 8)
themeLayout.Parent = themeBar

-- 7. Container de Controles
local container = Instance.new("ScrollingFrame")
container.Size = UDim2.new(1, -20, 1, -115)
container.Position = UDim2.new(0, 10, 0, 108)
container.BackgroundTransparency = 1
container.ScrollBarThickness = 4
container.CanvasSize = UDim2.new(0, 0, 0, 0)
container.AutomaticCanvasSize = Enum.AutomaticSize.Y
container.Parent = mainFrame

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 8)
layout.Parent = container

local themedCards = {}
local themedTexts = {}

local function addButton(text, callback)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, -6, 0, 38)
	btn.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
	btn.BackgroundTransparency = 0
	btn.Text = text
	btn.TextColor3 = Color3.fromRGB(235, 235, 235)
	btn.Font = Enum.Font.GothamSemibold
	btn.TextSize = 14
	btn.Parent = container

	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, 6)
	c.Parent = btn

	btn.MouseButton1Click:Connect(callback)
	table.insert(themedCards, btn)
	table.insert(themedTexts, btn)
end

-- 8. Controle de Velocidade (1 a 100)
local speedCard = Instance.new("Frame")
speedCard.Size = UDim2.new(1, -6, 0, 74)
speedCard.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
speedCard.BorderSizePixel = 0
speedCard.Parent = container
table.insert(themedCards, speedCard)

local speedCorner = Instance.new("UICorner")
speedCorner.CornerRadius = UDim.new(0, 6)
speedCorner.Parent = speedCard

local speedTitle = Instance.new("TextLabel")
speedTitle.Size = UDim2.new(0.55, 0, 0, 24)
speedTitle.Position = UDim2.new(0, 12, 0, 6)
speedTitle.BackgroundTransparency = 1
speedTitle.Text = "Velocidade: 16"
speedTitle.TextColor3 = Color3.fromRGB(235, 235, 235)
speedTitle.Font = Enum.Font.GothamSemibold
speedTitle.TextSize = 13
speedTitle.TextXAlignment = Enum.TextXAlignment.Left
speedTitle.Parent = speedCard
table.insert(themedTexts, speedTitle)

local speedInput = Instance.new("TextBox")
speedInput.Size = UDim2.new(0, 52, 0, 22)
speedInput.Position = UDim2.new(1, -134, 0, 7)
speedInput.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
speedInput.Text = "16"
speedInput.PlaceholderText = "1-100"
speedInput.TextColor3 = Color3.fromRGB(255, 255, 255)
speedInput.Font = Enum.Font.GothamBold
speedInput.TextSize = 12
speedInput.ClearTextOnFocus = false
speedInput.Parent = speedCard

local inputCorner = Instance.new("UICorner")
inputCorner.CornerRadius = UDim.new(0, 5)
inputCorner.Parent = speedInput

local resetSpeedBtn = Instance.new("TextButton")
resetSpeedBtn.Size = UDim2.new(0, 66, 0, 22)
resetSpeedBtn.Position = UDim2.new(1, -76, 0, 7)
resetSpeedBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 70)
resetSpeedBtn.Text = "Padrão"
resetSpeedBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
resetSpeedBtn.Font = Enum.Font.GothamSemibold
resetSpeedBtn.TextSize = 11
resetSpeedBtn.Parent = speedCard

local resetCorner = Instance.new("UICorner")
resetCorner.CornerRadius = UDim.new(0, 5)
resetCorner.Parent = resetSpeedBtn

local sliderBg = Instance.new("Frame")
sliderBg.Size = UDim2.new(1, -24, 0, 10)
sliderBg.Position = UDim2.new(0, 12, 0, 44)
sliderBg.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
sliderBg.BorderSizePixel = 0
sliderBg.Parent = speedCard

local sliderBgCorner = Instance.new("UICorner")
sliderBgCorner.CornerRadius = UDim.new(1, 0)
sliderBgCorner.Parent = sliderBg

local sliderFill = Instance.new("Frame")
sliderFill.Size = UDim2.new((DEFAULT_SPEED - MIN_SPEED) / (MAX_SPEED - MIN_SPEED), 0, 1, 0)
sliderFill.BackgroundColor3 = Color3.fromRGB(90, 140, 255)
sliderFill.BorderSizePixel = 0
sliderFill.Parent = sliderBg

local sliderFillCorner = Instance.new("UICorner")
sliderFillCorner.CornerRadius = UDim.new(1, 0)
sliderFillCorner.Parent = sliderFill

local sliderKnob = Instance.new("Frame")
sliderKnob.Size = UDim2.new(0, 16, 0, 16)
sliderKnob.AnchorPoint = Vector2.new(0.5, 0.5)
sliderKnob.Position = UDim2.new((DEFAULT_SPEED - MIN_SPEED) / (MAX_SPEED - MIN_SPEED), 0, 0.5, 0)
sliderKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
sliderKnob.BorderSizePixel = 0
sliderKnob.Parent = sliderBg

local knobCorner = Instance.new("UICorner")
knobCorner.CornerRadius = UDim.new(1, 0)
knobCorner.Parent = sliderKnob

local function applySpeedToCharacter(character)
	if isDestroyed or not character then return end
	local humanoid = character:FindFirstChildOfClass("Humanoid") or character:WaitForChild("Humanoid", 3)
	if humanoid then
		humanoid.WalkSpeed = currentSpeed
	end
end

local function setSpeed(value)
	if isDestroyed then return end
	local clamped = math.clamp(math.floor(value + 0.5), MIN_SPEED, MAX_SPEED)
	currentSpeed = clamped

	local alpha = (clamped - MIN_SPEED) / (MAX_SPEED - MIN_SPEED)
	sliderFill.Size = UDim2.new(alpha, 0, 1, 0)
	sliderKnob.Position = UDim2.new(alpha, 0, 0.5, 0)
	speedTitle.Text = "Velocidade: " .. tostring(clamped)
	speedInput.Text = tostring(clamped)

	applySpeedToCharacter(player.Character)
end

local slidingSpeed = false

local function updateSliderFromX(posX)
	if isDestroyed then return end
	local absPos = sliderBg.AbsolutePosition.X
	local absSize = sliderBg.AbsoluteSize.X
	if absSize <= 0 then return end

	local alpha = math.clamp((posX - absPos) / absSize, 0, 1)
	local newSpeed = MIN_SPEED + alpha * (MAX_SPEED - MIN_SPEED)
	setSpeed(newSpeed)
end

sliderBg.InputBegan:Connect(function(input)
	if isDestroyed then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		slidingSpeed = true
		updateSliderFromX(input.Position.X)
	end
end)

local sliderInputConn = UserInputService.InputChanged:Connect(function(input)
	if isDestroyed or not slidingSpeed then return end
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		updateSliderFromX(input.Position.X)
	end
end)

local sliderEndConn = UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		slidingSpeed = false
	end
end)

speedInput.FocusLost:Connect(function()
	if isDestroyed then return end
	local typed = tonumber(speedInput.Text)
	if typed then
		setSpeed(typed)
	else
		speedInput.Text = tostring(currentSpeed)
	end
end)

resetSpeedBtn.MouseButton1Click:Connect(function()
	setSpeed(DEFAULT_SPEED)
end)

-- 9. Controle de Fly e Velocidade do Fly (1 a 500)
local flyCard = Instance.new("Frame")
flyCard.Size = UDim2.new(1, -6, 0, 82)
flyCard.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
flyCard.BorderSizePixel = 0
flyCard.Parent = container
table.insert(themedCards, flyCard)

local flyCorner = Instance.new("UICorner")
flyCorner.CornerRadius = UDim.new(0, 6)
flyCorner.Parent = flyCard

local flyTitle = Instance.new("TextLabel")
flyTitle.Size = UDim2.new(0.45, 0, 0, 24)
flyTitle.Position = UDim2.new(0, 12, 0, 6)
flyTitle.BackgroundTransparency = 1
flyTitle.Text = "Vel. Fly: " .. tostring(DEFAULT_FLY_SPEED)
flyTitle.TextColor3 = Color3.fromRGB(235, 235, 235)
flyTitle.Font = Enum.Font.GothamSemibold
flyTitle.TextSize = 13
flyTitle.TextXAlignment = Enum.TextXAlignment.Left
flyTitle.Parent = flyCard
table.insert(themedTexts, flyTitle)

local flySpeedInput = Instance.new("TextBox")
flySpeedInput.Size = UDim2.new(0, 56, 0, 22)
flySpeedInput.Position = UDim2.new(1, -166, 0, 7)
flySpeedInput.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
flySpeedInput.Text = tostring(DEFAULT_FLY_SPEED)
flySpeedInput.PlaceholderText = "1-500"
flySpeedInput.TextColor3 = Color3.fromRGB(255, 255, 255)
flySpeedInput.Font = Enum.Font.GothamBold
flySpeedInput.TextSize = 12
flySpeedInput.ClearTextOnFocus = false
flySpeedInput.Parent = flyCard

local flyInputCorner = Instance.new("UICorner")
flyInputCorner.CornerRadius = UDim.new(0, 5)
flyInputCorner.Parent = flySpeedInput

local flyToggleBtn = Instance.new("TextButton")
flyToggleBtn.Size = UDim2.new(0, 96, 0, 24)
flyToggleBtn.Position = UDim2.new(1, -104, 0, 6)
flyToggleBtn.BackgroundColor3 = Color3.fromRGB(65, 65, 82)
flyToggleBtn.Text = "Fly: OFF"
flyToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
flyToggleBtn.Font = Enum.Font.GothamBold
flyToggleBtn.TextSize = 12
flyToggleBtn.Parent = flyCard

local flyBtnCorner = Instance.new("UICorner")
flyBtnCorner.CornerRadius = UDim.new(0, 5)
flyBtnCorner.Parent = flyToggleBtn

local flySliderBg = Instance.new("Frame")
flySliderBg.Size = UDim2.new(1, -24, 0, 10)
flySliderBg.Position = UDim2.new(0, 12, 0, 44)
flySliderBg.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
flySliderBg.BorderSizePixel = 0
flySliderBg.Parent = flyCard

local flySliderBgCorner = Instance.new("UICorner")
flySliderBgCorner.CornerRadius = UDim.new(1, 0)
flySliderBgCorner.Parent = flySliderBg

local flySliderFill = Instance.new("Frame")
flySliderFill.Size = UDim2.new((DEFAULT_FLY_SPEED - MIN_FLY_SPEED) / (MAX_FLY_SPEED - MIN_FLY_SPEED), 0, 1, 0)
flySliderFill.BackgroundColor3 = Color3.fromRGB(130, 95, 255)
flySliderFill.BorderSizePixel = 0
flySliderFill.Parent = flySliderBg

local flySliderFillCorner = Instance.new("UICorner")
flySliderFillCorner.CornerRadius = UDim.new(1, 0)
flySliderFillCorner.Parent = flySliderFill

local flySliderKnob = Instance.new("Frame")
flySliderKnob.Size = UDim2.new(0, 16, 0, 16)
flySliderKnob.AnchorPoint = Vector2.new(0.5, 0.5)
flySliderKnob.Position = UDim2.new((DEFAULT_FLY_SPEED - MIN_FLY_SPEED) / (MAX_FLY_SPEED - MIN_FLY_SPEED), 0, 0.5, 0)
flySliderKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
flySliderKnob.BorderSizePixel = 0
flySliderKnob.Parent = flySliderBg

local flyKnobCorner = Instance.new("UICorner")
flyKnobCorner.CornerRadius = UDim.new(1, 0)
flyKnobCorner.Parent = flySliderKnob

local flyHintLabel = Instance.new("TextLabel")
flyHintLabel.Size = UDim2.new(1, -24, 0, 16)
flyHintLabel.Position = UDim2.new(0, 12, 0, 60)
flyHintLabel.BackgroundTransparency = 1
flyHintLabel.Text = "WASD + Space (subir) + Ctrl (descer)"
flyHintLabel.TextColor3 = Color3.fromRGB(185, 185, 200)
flyHintLabel.Font = Enum.Font.Gotham
flyHintLabel.TextSize = 11
flyHintLabel.TextXAlignment = Enum.TextXAlignment.Left
flyHintLabel.Parent = flyCard
table.insert(themedTexts, flyHintLabel)

local flyAttachment
local flyLinearVelocity
local flyAlignOrientation
local flyRenderConn

local function clearFlyRig()
	if flyRenderConn then
		flyRenderConn:Disconnect()
		flyRenderConn = nil
	end
	if flyLinearVelocity then
		flyLinearVelocity:Destroy()
		flyLinearVelocity = nil
	end
	if flyAlignOrientation then
		flyAlignOrientation:Destroy()
		flyAlignOrientation = nil
	end
	if flyAttachment then
		flyAttachment:Destroy()
		flyAttachment = nil
	end
end

local function stopFlyCharacter(character)
	clearFlyRig()
	if not character then return end
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	if humanoid then
		humanoid.PlatformStand = false
	end
end

local function setFlySpeed(value)
	if isDestroyed then return end
	local clamped = math.clamp(math.floor(value + 0.5), MIN_FLY_SPEED, MAX_FLY_SPEED)
	currentFlySpeed = clamped

	local alpha = (clamped - MIN_FLY_SPEED) / (MAX_FLY_SPEED - MIN_FLY_SPEED)
	flySliderFill.Size = UDim2.new(alpha, 0, 1, 0)
	flySliderKnob.Position = UDim2.new(alpha, 0, 0.5, 0)
	flyTitle.Text = "Vel. Fly: " .. tostring(clamped)
	flySpeedInput.Text = tostring(clamped)
end

local slidingFlySpeed = false

local function updateFlySliderFromX(posX)
	if isDestroyed then return end
	local absPos = flySliderBg.AbsolutePosition.X
	local absSize = flySliderBg.AbsoluteSize.X
	if absSize <= 0 then return end

	local alpha = math.clamp((posX - absPos) / absSize, 0, 1)
	local newSpeed = MIN_FLY_SPEED + alpha * (MAX_FLY_SPEED - MIN_FLY_SPEED)
	setFlySpeed(newSpeed)
end

flySliderBg.InputBegan:Connect(function(input)
	if isDestroyed then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		slidingFlySpeed = true
		updateFlySliderFromX(input.Position.X)
	end
end)

local flySliderInputConn = UserInputService.InputChanged:Connect(function(input)
	if isDestroyed or not slidingFlySpeed then return end
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		updateFlySliderFromX(input.Position.X)
	end
end)

local flySliderEndConn = UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		slidingFlySpeed = false
	end
end)

flySpeedInput.FocusLost:Connect(function()
	if isDestroyed then return end
	local typed = tonumber(flySpeedInput.Text)
	if typed then
		setFlySpeed(typed)
	else
		flySpeedInput.Text = tostring(currentFlySpeed)
	end
end)

local function getFlyDirection(humanoid)
	local cam = workspace.CurrentCamera or camera
	local moveDir = humanoid.MoveDirection
	local dir = Vector3.zero

	if moveDir.Magnitude > 0.01 then
		local camLook = cam.CFrame.LookVector
		local camRight = cam.CFrame.RightVector
		local flatLook = Vector3.new(camLook.X, 0, camLook.Z)
		local flatRight = Vector3.new(camRight.X, 0, camRight.Z)
		if flatLook.Magnitude > 0.001 then flatLook = flatLook.Unit end
		if flatRight.Magnitude > 0.001 then flatRight = flatRight.Unit end

		local forwardAmt = moveDir:Dot(flatLook)
		local rightAmt = moveDir:Dot(flatRight)

		-- Se a câmera estiver inclinada para cima/baixo, acompanha levemente o eixo Y ao avançar
		local lookWithPitch = (flatLook + Vector3.new(0, camLook.Y * 0.65, 0)).Unit
		dir += (lookWithPitch * forwardAmt) + (flatRight * rightAmt)
	end

	if not UserInputService:GetFocusedTextBox() then
		if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
			dir += Vector3.new(0, 1, 0)
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) or UserInputService:IsKeyDown(Enum.KeyCode.C) then
			dir -= Vector3.new(0, 1, 0)
		end
	end

	if dir.Magnitude > 1 then
		dir = dir.Unit
	end

	return dir
end

local function startFlyCharacter(character)
	clearFlyRig()
	if isDestroyed or not flyEnabled or not character then return end

	local humanoid = character:FindFirstChildOfClass("Humanoid") or character:WaitForChild("Humanoid", 4)
	local root = character:FindFirstChild("HumanoidRootPart") or character:WaitForChild("HumanoidRootPart", 4)
	if not humanoid or not root then return end

	humanoid.PlatformStand = true
	root.AssemblyLinearVelocity = Vector3.zero

	local att = Instance.new("Attachment")
	att.Name = "BlackHubFlyAttachment"
	att.Parent = root

	local lv = Instance.new("LinearVelocity")
	lv.Name = "BlackHubFlyVelocity"
	lv.AttachmentStorage = att
	lv.Attachment0 = att
	lv.MaxForce = math.huge
	lv.VectorVelocity = Vector3.zero
	lv.RelativeTo = Enum.ActuatorRelativeTo.World
	lv.Parent = root

	local ao = Instance.new("AlignOrientation")
	ao.Name = "BlackHubFlyAlign"
	ao.Attachment0 = att
	ao.MaxTorque = math.huge
	ao.Responsiveness = 25
	ao.Mode = Enum.OrientationAlignmentMode.OneAttachment
	ao.CFrame = root.CFrame
	ao.Parent = root

	flyAttachment = att
	flyLinearVelocity = lv
	flyAlignOrientation = ao

	flyRenderConn = RunService.RenderStepped:Connect(function()
		if isDestroyed or not flyEnabled then return end
		if not humanoid.Parent or not root.Parent then return end

		local cam = workspace.CurrentCamera or camera
		local dir = getFlyDirection(humanoid)
		lv.VectorVelocity = dir * currentFlySpeed

		local camLook = cam.CFrame.LookVector
		local flatLook = Vector3.new(camLook.X, 0, camLook.Z)
		if flatLook.Magnitude > 0.001 then
			ao.CFrame = CFrame.lookAt(root.Position, root.Position + flatLook.Unit)
		end
	end)
end

local function refreshFlyState()
	if isDestroyed then return end

	flyToggleBtn.Text = flyEnabled and "Fly: ON" or "Fly: OFF"
	flyToggleBtn.BackgroundColor3 = flyEnabled and Color3.fromRGB(115, 75, 235) or Color3.fromRGB(65, 65, 82)

	if flyEnabled then
		startFlyCharacter(player.Character)
	else
		stopFlyCharacter(player.Character)
	end
end

flyToggleBtn.MouseButton1Click:Connect(function()
	if isDestroyed then return end
	flyEnabled = not flyEnabled
	refreshFlyState()
end)

-- 10. Controle de ESP (Mostrar / Ocultar Nome)
local espCard = Instance.new("Frame")
espCard.Size = UDim2.new(1, -6, 0, 44)
espCard.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
espCard.BorderSizePixel = 0
espCard.Parent = container
table.insert(themedCards, espCard)

local espCorner = Instance.new("UICorner")
espCorner.CornerRadius = UDim.new(0, 6)
espCorner.Parent = espCard

local espLabel = Instance.new("TextLabel")
espLabel.Size = UDim2.new(0.32, 0, 1, 0)
espLabel.Position = UDim2.new(0, 12, 0, 0)
espLabel.BackgroundTransparency = 1
espLabel.Text = "ESP Jogadores"
espLabel.TextColor3 = Color3.fromRGB(235, 235, 235)
espLabel.Font = Enum.Font.GothamSemibold
espLabel.TextSize = 13
espLabel.TextXAlignment = Enum.TextXAlignment.Left
espLabel.Parent = espCard
table.insert(themedTexts, espLabel)

local espToggleBtn = Instance.new("TextButton")
espToggleBtn.Size = UDim2.new(0, 96, 0, 28)
espToggleBtn.Position = UDim2.new(1, -214, 0.5, -14)
espToggleBtn.BackgroundColor3 = Color3.fromRGB(65, 65, 82)
espToggleBtn.Text = "ESP: OFF"
espToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
espToggleBtn.Font = Enum.Font.GothamBold
espToggleBtn.TextSize = 12
espToggleBtn.Parent = espCard

local espBtnCorner = Instance.new("UICorner")
espBtnCorner.CornerRadius = UDim.new(0, 5)
espBtnCorner.Parent = espToggleBtn

local nameToggleBtn = Instance.new("TextButton")
nameToggleBtn.Size = UDim2.new(0, 102, 0, 28)
nameToggleBtn.Position = UDim2.new(1, -112, 0.5, -14)
nameToggleBtn.BackgroundColor3 = Color3.fromRGB(45, 110, 210)
nameToggleBtn.Text = "Nome: Mostrar"
nameToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
nameToggleBtn.Font = Enum.Font.GothamBold
nameToggleBtn.TextSize = 11
nameToggleBtn.Parent = espCard

local nameBtnCorner = Instance.new("UICorner")
nameBtnCorner.CornerRadius = UDim.new(0, 5)
nameBtnCorner.Parent = nameToggleBtn

local function clearPlayerEsp(targetPlayer)
	local data = espObjects[targetPlayer]
	if data then
		if data.highlight then data.highlight:Destroy() end
		if data.billboard then data.billboard:Destroy() end
		espObjects[targetPlayer] = nil
	end
end

local function clearAllEsp()
	for targetPlayer in pairs(espObjects) do
		clearPlayerEsp(targetPlayer)
	end
end

local function applyEspToCharacter(targetPlayer, character)
	if isDestroyed or not espEnabled or targetPlayer == player or not character then return end

	clearPlayerEsp(targetPlayer)

	local highlight = Instance.new("Highlight")
	highlight.Name = "BlackHubESP"
	highlight.Adornee = character
	highlight.FillColor = Color3.fromRGB(255, 70, 70)
	highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
	highlight.FillTransparency = 0.55
	highlight.OutlineTransparency = 0
	highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	highlight.Parent = screenGui

	local head = character:FindFirstChild("Head") or character:WaitForChild("Head", 3)
	local billboard
	if head then
		billboard = Instance.new("BillboardGui")
		billboard.Name = "BlackHubNameTag"
		billboard.Adornee = head
		billboard.Size = UDim2.new(0, 160, 0, 28)
		billboard.StudsOffset = Vector3.new(0, 2.4, 0)
		billboard.AlwaysOnTop = true
		billboard.Enabled = showEspNames
		billboard.Parent = screenGui

		local nameLabel = Instance.new("TextLabel")
		nameLabel.Size = UDim2.new(1, 0, 1, 0)
		nameLabel.BackgroundTransparency = 1
		nameLabel.Text = targetPlayer.DisplayName .. " (@" .. targetPlayer.Name .. ")"
		nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
		nameLabel.TextStrokeTransparency = 0.25
		nameLabel.Font = Enum.Font.GothamBold
		nameLabel.TextSize = 12
		nameLabel.Parent = billboard
	end

	espObjects[targetPlayer] = {
		highlight = highlight,
		billboard = billboard,
	}
end

local function refreshEspVisuals()
	if isDestroyed then return end

	espToggleBtn.Text = espEnabled and "ESP: ON" or "ESP: OFF"
	espToggleBtn.BackgroundColor3 = espEnabled and Color3.fromRGB(45, 165, 95) or Color3.fromRGB(65, 65, 82)

	nameToggleBtn.Text = showEspNames and "Nome: Mostrar" or "Nome: Ocultar"
	nameToggleBtn.BackgroundColor3 = showEspNames and Color3.fromRGB(45, 110, 210) or Color3.fromRGB(85, 85, 98)

	if not espEnabled then
		clearAllEsp()
		return
	end

	for _, otherPlayer in ipairs(Players:GetPlayers()) do
		if otherPlayer ~= player and otherPlayer.Character then
			applyEspToCharacter(otherPlayer, otherPlayer.Character)
		end
	end

	for _, data in pairs(espObjects) do
		if data.billboard then
			data.billboard.Enabled = showEspNames
		end
	end
end

local function hookPlayerEsp(otherPlayer)
	if otherPlayer == player or playerConnections[otherPlayer] then return end

	local conns = {}
	table.insert(conns, otherPlayer.CharacterAdded:Connect(function(char)
		if not isDestroyed and espEnabled then
			applyEspToCharacter(otherPlayer, char)
		end
	end))

	table.insert(conns, otherPlayer.CharacterRemoving:Connect(function()
		clearPlayerEsp(otherPlayer)
	end))

	playerConnections[otherPlayer] = conns
end

local function unhookPlayerEsp(otherPlayer)
	clearPlayerEsp(otherPlayer)
	local conns = playerConnections[otherPlayer]
	if conns then
		for _, c in ipairs(conns) do
			c:Disconnect()
		end
		playerConnections[otherPlayer] = nil
	end
end

for _, existingPlayer in ipairs(Players:GetPlayers()) do
	hookPlayerEsp(existingPlayer)
end

espToggleBtn.MouseButton1Click:Connect(function()
	if isDestroyed then return end
	espEnabled = not espEnabled
	refreshEspVisuals()
end)

nameToggleBtn.MouseButton1Click:Connect(function()
	if isDestroyed then return end
	showEspNames = not showEspNames
	refreshEspVisuals()
end)

-- 11. Controle de Teleporte para Jogador
local tpCard = Instance.new("Frame")
tpCard.Size = UDim2.new(1, -6, 0, 74)
tpCard.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
tpCard.BorderSizePixel = 0
tpCard.Parent = container
table.insert(themedCards, tpCard)

local tpCorner = Instance.new("UICorner")
tpCorner.CornerRadius = UDim.new(0, 6)
tpCorner.Parent = tpCard

local tpHeader = Instance.new("TextLabel")
tpHeader.Size = UDim2.new(0.55, 0, 0, 22)
tpHeader.Position = UDim2.new(0, 12, 0, 6)
tpHeader.BackgroundTransparency = 1
tpHeader.Text = "Teleporte para Jogador"
tpHeader.TextColor3 = Color3.fromRGB(235, 235, 235)
tpHeader.Font = Enum.Font.GothamSemibold
tpHeader.TextSize = 13
tpHeader.TextXAlignment = Enum.TextXAlignment.Left
tpHeader.Parent = tpCard
table.insert(themedTexts, tpHeader)

local refreshTpBtn = Instance.new("TextButton")
refreshTpBtn.Size = UDim2.new(0, 72, 0, 22)
refreshTpBtn.Position = UDim2.new(1, -162, 0, 7)
refreshTpBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 70)
refreshTpBtn.Text = "Atualizar"
refreshTpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
refreshTpBtn.Font = Enum.Font.GothamSemibold
refreshTpBtn.TextSize = 11
refreshTpBtn.Parent = tpCard

local refreshCorner = Instance.new("UICorner")
refreshCorner.CornerRadius = UDim.new(0, 5)
refreshCorner.Parent = refreshTpBtn

local teleportBtn = Instance.new("TextButton")
teleportBtn.Size = UDim2.new(0, 82, 0, 22)
teleportBtn.Position = UDim2.new(1, -84, 0, 7)
teleportBtn.BackgroundColor3 = Color3.fromRGB(45, 155, 110)
teleportBtn.Text = "Teleportar"
teleportBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
teleportBtn.Font = Enum.Font.GothamBold
teleportBtn.TextSize = 11
teleportBtn.Parent = tpCard

local tpBtnCorner = Instance.new("UICorner")
tpBtnCorner.CornerRadius = UDim.new(0, 5)
tpBtnCorner.Parent = teleportBtn

local prevPlayerBtn = Instance.new("TextButton")
prevPlayerBtn.Size = UDim2.new(0, 32, 0, 26)
prevPlayerBtn.Position = UDim2.new(0, 12, 0, 38)
prevPlayerBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 58)
prevPlayerBtn.Text = "<"
prevPlayerBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
prevPlayerBtn.Font = Enum.Font.GothamBold
prevPlayerBtn.TextSize = 14
prevPlayerBtn.Parent = tpCard

local prevCorner = Instance.new("UICorner")
prevCorner.CornerRadius = UDim.new(0, 5)
prevCorner.Parent = prevPlayerBtn

local selectedPlayerLabel = Instance.new("TextLabel")
selectedPlayerLabel.Size = UDim2.new(1, -96, 0, 26)
selectedPlayerLabel.Position = UDim2.new(0, 48, 0, 38)
selectedPlayerLabel.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
selectedPlayerLabel.Text = "Nenhum jogador"
selectedPlayerLabel.TextColor3 = Color3.fromRGB(235, 235, 235)
selectedPlayerLabel.Font = Enum.Font.GothamSemibold
selectedPlayerLabel.TextSize = 12
selectedPlayerLabel.TextTruncate = Enum.TextTruncate.AtEnd
selectedPlayerLabel.Parent = tpCard

local selCorner = Instance.new("UICorner")
selCorner.CornerRadius = UDim.new(0, 5)
selCorner.Parent = selectedPlayerLabel

local nextPlayerBtn = Instance.new("TextButton")
nextPlayerBtn.Size = UDim2.new(0, 32, 0, 26)
nextPlayerBtn.Position = UDim2.new(1, -44, 0, 38)
nextPlayerBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 58)
nextPlayerBtn.Text = ">"
nextPlayerBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
nextPlayerBtn.Font = Enum.Font.GothamBold
nextPlayerBtn.TextSize = 14
nextPlayerBtn.Parent = tpCard

local nextCorner = Instance.new("UICorner")
nextCorner.CornerRadius = UDim.new(0, 5)
nextCorner.Parent = nextPlayerBtn

local function updateSelectedPlayerDisplay()
	if isDestroyed then return end
	if #tpTargets == 0 then
		selectedTpIndex = 1
		selectedPlayerLabel.Text = "Nenhum outro jogador"
		return
	end

	selectedTpIndex = math.clamp(selectedTpIndex, 1, #tpTargets)
	local target = tpTargets[selectedTpIndex]
	if target then
		selectedPlayerLabel.Text = target.DisplayName .. " (@" .. target.Name .. ")"
	end
end

local function refreshPlayerList(keepTarget)
	if isDestroyed then return end
	local previousTarget = keepTarget and tpTargets[selectedTpIndex] or nil

	table.clear(tpTargets)
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= player then
			table.insert(tpTargets, plr)
		end
	end

	table.sort(tpTargets, function(a, b)
		return a.Name:lower() < b.Name:lower()
	end)

	if previousTarget then
		local foundIndex = table.find(tpTargets, previousTarget)
		selectedTpIndex = foundIndex or 1
	else
		selectedTpIndex = 1
	end

	updateSelectedPlayerDisplay()
end

local function teleportToSelectedPlayer()
	if isDestroyed or #tpTargets == 0 then return end
	local target = tpTargets[selectedTpIndex]
	if not target or not target.Parent then
		refreshPlayerList(false)
		return
	end

	local myChar = player.Character
	local targetChar = target.Character
	local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
	local targetRoot = targetChar and targetChar:FindFirstChild("HumanoidRootPart")

	if myRoot and targetRoot then
		myRoot.CFrame = targetRoot.CFrame * CFrame.new(0, 0, 3.5)
	end
end

prevPlayerBtn.MouseButton1Click:Connect(function()
	if isDestroyed or #tpTargets == 0 then return end
	selectedTpIndex -= 1
	if selectedTpIndex < 1 then
		selectedTpIndex = #tpTargets
	end
	updateSelectedPlayerDisplay()
end)

nextPlayerBtn.MouseButton1Click:Connect(function()
	if isDestroyed or #tpTargets == 0 then return end
	selectedTpIndex += 1
	if selectedTpIndex > #tpTargets then
		selectedTpIndex = 1
	end
	updateSelectedPlayerDisplay()
end)

refreshTpBtn.MouseButton1Click:Connect(function()
	refreshPlayerList(true)
end)

teleportBtn.MouseButton1Click:Connect(teleportToSelectedPlayer)

-- 12. Controle de Fling ao Tocar (Voar para muito longe)
local flingCard = Instance.new("Frame")
flingCard.Size = UDim2.new(1, -6, 0, 44)
flingCard.BackgroundColor3 = Color3.fromRGB(30, 30, 38)
flingCard.BorderSizePixel = 0
flingCard.Parent = container
table.insert(themedCards, flingCard)

local flingCorner = Instance.new("UICorner")
flingCorner.CornerRadius = UDim.new(0, 6)
flingCorner.Parent = flingCard

local flingLabel = Instance.new("TextLabel")
flingLabel.Size = UDim2.new(0.55, 0, 1, 0)
flingLabel.Position = UDim2.new(0, 12, 0, 0)
flingLabel.BackgroundTransparency = 1
flingLabel.Text = "Fling ao Tocar (Longe)"
flingLabel.TextColor3 = Color3.fromRGB(235, 235, 235)
flingLabel.Font = Enum.Font.GothamSemibold
flingLabel.TextSize = 13
flingLabel.TextXAlignment = Enum.TextXAlignment.Left
flingLabel.Parent = flingCard
table.insert(themedTexts, flingLabel)

local flingToggleBtn = Instance.new("TextButton")
flingToggleBtn.Size = UDim2.new(0, 110, 0, 28)
flingToggleBtn.Position = UDim2.new(1, -120, 0.5, -14)
flingToggleBtn.BackgroundColor3 = Color3.fromRGB(65, 65, 82)
flingToggleBtn.Text = "Fling: OFF"
flingToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
flingToggleBtn.Font = Enum.Font.GothamBold
flingToggleBtn.TextSize = 12
flingToggleBtn.Parent = flingCard

local flingBtnCorner = Instance.new("UICorner")
flingBtnCorner.CornerRadius = UDim.new(0, 5)
flingBtnCorner.Parent = flingToggleBtn

local flingTouchConn

local function disconnectFlingTouch()
	if flingTouchConn then
		flingTouchConn:Disconnect()
		flingTouchConn = nil
	end
end

local function flingPartOrCharacter(hitPart, myRoot)
	if not hitPart or not hitPart:IsA("BasePart") or hitPart.Anchored then return end

	local model = hitPart:FindFirstAncestorOfClass("Model")
	local targetRoot = (model and model:FindFirstChild("HumanoidRootPart")) or hitPart
	if not targetRoot or not targetRoot:IsA("BasePart") or targetRoot.Anchored then return end

	local key = model or targetRoot
	local now = os.clock()
	if flingCooldowns[key] and (now - flingCooldowns[key]) < FLING_COOLDOWN then
		return
	end
	flingCooldowns[key] = now

	local direction = (targetRoot.Position - myRoot.Position)
	if direction.Magnitude < 0.01 then
		direction = myRoot.CFrame.LookVector
	else
		direction = direction.Unit
	end

	local launchVelocity = (direction * 240) + Vector3.new(0, 160, 0)
	targetRoot.AssemblyLinearVelocity = launchVelocity
	targetRoot:ApplyImpulse(launchVelocity * targetRoot.AssemblyMass)
end

local function hookCharacterFling(character)
	disconnectFlingTouch()
	if isDestroyed or not touchFlingEnabled or not character then return end

	local root = character:FindFirstChild("HumanoidRootPart") or character:WaitForChild("HumanoidRootPart", 4)
	if not root then return end

	flingTouchConn = root.Touched:Connect(function(hit)
		if isDestroyed or not touchFlingEnabled then return end
		if not hit or hit:IsDescendantOf(character) then return end
		flingPartOrCharacter(hit, root)
	end)
end

local function refreshFlingState()
	if isDestroyed then return end

	flingToggleBtn.Text = touchFlingEnabled and "Fling: ON" or "Fling: OFF"
	flingToggleBtn.BackgroundColor3 = touchFlingEnabled and Color3.fromRGB(215, 75, 55) or Color3.fromRGB(65, 65, 82)

	if touchFlingEnabled then
		hookCharacterFling(player.Character)
	else
		disconnectFlingTouch()
	end
end

flingToggleBtn.MouseButton1Click:Connect(function()
	if isDestroyed then return end
	touchFlingEnabled = not touchFlingEnabled
	refreshFlingState()
end)

local charAddedConn = player.CharacterAdded:Connect(function(char)
	applySpeedToCharacter(char)
	if touchFlingEnabled then
		hookCharacterFling(char)
	end
	if flyEnabled then
		startFlyCharacter(char)
	end
end)

local playerAddedConn = Players.PlayerAdded:Connect(function(newPlayer)
	hookPlayerEsp(newPlayer)
	refreshPlayerList(true)
end)

local playerRemovingConn = Players.PlayerRemoving:Connect(function(leavingPlayer)
	unhookPlayerEsp(leavingPlayer)
	refreshPlayerList(true)
end)

refreshPlayerList(false)

-- 13. Temas (Preto / Branco / Transparente)
local themes = {
	Preto = {
		panelColor = Color3.fromRGB(18, 18, 22),
		panelTransparency = 0,
		topColor = Color3.fromRGB(12, 12, 15),
		topTransparency = 0,
		textColor = Color3.fromRGB(255, 255, 255),
		cardColor = Color3.fromRGB(30, 30, 38),
		cardTransparency = 0,
		cardTextColor = Color3.fromRGB(235, 235, 235),
	},
	Branco = {
		panelColor = Color3.fromRGB(245, 245, 248),
		panelTransparency = 0,
		topColor = Color3.fromRGB(225, 225, 232),
		topTransparency = 0,
		textColor = Color3.fromRGB(20, 20, 24),
		cardColor = Color3.fromRGB(210, 210, 218),
		cardTransparency = 0,
		cardTextColor = Color3.fromRGB(20, 20, 24),
	},
	Transparente = {
		panelColor = Color3.fromRGB(18, 18, 22),
		panelTransparency = 0.75,
		topColor = Color3.fromRGB(12, 12, 15),
		topTransparency = 0.65,
		textColor = Color3.fromRGB(255, 255, 255),
		cardColor = Color3.fromRGB(28, 28, 36),
		cardTransparency = 0.45,
		cardTextColor = Color3.fromRGB(255, 255, 255),
	},
}

local function applyTheme(themeName)
	if isDestroyed then return end
	local t = themes[themeName]
	if not t then return end

	local info = TweenInfo.new(0.25, Enum.EasingStyle.Sine, Enum.EasingDirection.Out)

	TweenService:Create(mainFrame, info, {
		BackgroundColor3 = t.panelColor,
		BackgroundTransparency = t.panelTransparency,
	}):Play()

	TweenService:Create(topBar, info, {
		BackgroundColor3 = t.topColor,
		BackgroundTransparency = t.topTransparency,
	}):Play()

	TweenService:Create(title, info, { TextColor3 = t.textColor }):Play()
	TweenService:Create(themeLabel, info, { TextColor3 = t.textColor }):Play()

	for _, card in ipairs(themedCards) do
		TweenService:Create(card, info, {
			BackgroundColor3 = t.cardColor,
			BackgroundTransparency = t.cardTransparency,
		}):Play()
	end

	for _, txt in ipairs(themedTexts) do
		TweenService:Create(txt, info, {
			TextColor3 = t.cardTextColor,
		}):Play()
	end
end

local function createThemeButton(labelText, themeKey, bgColor, textColor)
	local tBtn = Instance.new("TextButton")
	tBtn.Size = UDim2.new(0, 110, 1, 0)
	tBtn.BackgroundColor3 = bgColor
	tBtn.Text = labelText
	tBtn.TextColor3 = textColor
	tBtn.Font = Enum.Font.GothamBold
	tBtn.TextSize = 12
	tBtn.Parent = themeBar

	local tc = Instance.new("UICorner")
	tc.CornerRadius = UDim.new(0, 6)
	tc.Parent = tBtn

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(120, 120, 135)
	stroke.Thickness = 1
	stroke.Parent = tBtn

	tBtn.MouseButton1Click:Connect(function()
		applyTheme(themeKey)
	end)
end

createThemeButton("Preto", "Preto", Color3.fromRGB(18, 18, 22), Color3.fromRGB(255, 255, 255))
createThemeButton("Branco", "Branco", Color3.fromRGB(245, 245, 248), Color3.fromRGB(20, 20, 24))
createThemeButton("Transparente", "Transparente", Color3.fromRGB(45, 45, 58), Color3.fromRGB(255, 255, 255))

-- 14. Arrastar painel (bloqueado quando isLocked == true)
local dragging = false
local dragInput
local dragStart
local startPos

local function updateDrag(input)
	if isDestroyed or isLocked or not dragging or not startPos or not dragStart then return end
	local delta = input.Position - dragStart
	mainFrame.Position = UDim2.fromOffset(startPos.X + delta.X, startPos.Y + delta.Y)
end

topBar.InputBegan:Connect(function(input)
	if isDestroyed or isLocked then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.AbsolutePosition

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

topBar.InputChanged:Connect(function(input)
	if isDestroyed or isLocked then return end
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end)

local dragConn = UserInputService.InputChanged:Connect(function(input)
	if isDestroyed or isLocked then return end
	if input == dragInput and dragging then
		updateDrag(input)
	end
end)

-- 15. Trava de Shift
local lockConn = UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if isDestroyed or gameProcessed then return end
	if input.KeyCode == LOCK_KEY then
		isLocked = not isLocked
		if isLocked then
			dragging = false
		end
		updateTitle()
	end
end)

-- 16. Animação de abertura, Minimizar e Excluir
local function playOpenAnimation()
	if isDestroyed then return end
	uiScale.Scale = 0.75
	mainFrame.Visible = true

	local tweenInfo = TweenInfo.new(0.35, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
	TweenService:Create(uiScale, tweenInfo, { Scale = 1 }):Play()
end

minBtn.MouseButton1Click:Connect(function()
	if isDestroyed then return end
	isMinimized = not isMinimized

	local targetSize = isMinimized and MINIMIZED_SIZE or NORMAL_SIZE
	local showContent = not isMinimized

	themeLabel.Visible = showContent
	themeBar.Visible = showContent
	container.Visible = showContent
	minBtn.Text = isMinimized and "+" or "-"

	local info = TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
	TweenService:Create(mainFrame, info, { Size = targetSize }):Play()
end)

destroyBtn.MouseButton1Click:Connect(function()
	if isDestroyed then return end
	isDestroyed = true
	dragging = false
	slidingSpeed = false
	slidingFlySpeed = false
	espEnabled = false
	touchFlingEnabled = false
	flyEnabled = false

	stopFlyCharacter(player.Character)
	disconnectFlingTouch()
	clearAllEsp()
	for targetPlayer in pairs(playerConnections) do
		unhookPlayerEsp(targetPlayer)
	end

	local char = player.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum then
		hum.WalkSpeed = DEFAULT_SPEED
	end

	if dragConn then dragConn:Disconnect() end
	if lockConn then lockConn:Disconnect() end
	if sliderInputConn then sliderInputConn:Disconnect() end
	if sliderEndConn then sliderEndConn:Disconnect() end
	if flySliderInputConn then flySliderInputConn:Disconnect() end
	if flySliderEndConn then flySliderEndConn:Disconnect() end
	if charAddedConn then charAddedConn:Disconnect() end
	if playerAddedConn then playerAddedConn:Disconnect() end
	if playerRemovingConn then playerRemovingConn:Disconnect() end

	if screenGui then
		screenGui:Destroy()
	end
	script:Destroy()
end)

openBtn.MouseButton1Click:Connect(function()
	if isDestroyed then return end
	if not mainFrame.Visible then
		playOpenAnimation()
	end
end)

-- Botão de exemplo
addButton("Testar Mensagem no Console", function()
	print("Black Hub funcionando!")
end)

task.wait(0.2)
playOpenAnimation()
