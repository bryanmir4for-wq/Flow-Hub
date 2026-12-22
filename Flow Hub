--========================================================
-- FLOW HUB 3.2 | RED EDITION
-- ACS 2.0.1 COMPATIBLE
-- DETECCAO AUTOMATICA DE DUMMIES NO WORKSPACE
--========================================================

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

--========================================================
-- REMOVER VERSAO ANTERIOR
--========================================================

local old = playerGui:FindFirstChild("FlowHub")
if old then
	old:Destroy()
end

pcall(function()
	RunService:UnbindFromRenderStep("FlowHubAim")
end)

--========================================================
-- DETECCAO AUTOMATICA DE DUMMIES
-- PROCURA EM TODO O WORKSPACE
--========================================================

local function getTrainingTargets()
	local found = {}
	local playerCharacters = {}

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr.Character then
			playerCharacters[plr.Character] = true
		end
	end

	for _, object in ipairs(workspace:GetDescendants()) do
		if object:IsA("Model")
			and object ~= player.Character
			and not playerCharacters[object] then

			local humanoid = object:FindFirstChildOfClass("Humanoid")
			local head = object:FindFirstChild("Head", true)
			local root = object:FindFirstChild("HumanoidRootPart", true)

			local validPart =
				(head and head:IsA("BasePart"))
				or (root and root:IsA("BasePart"))

			if humanoid and humanoid.Health > 0 and validPart then
				table.insert(found, object)
			end
		end
	end

	return found
end

--========================================================
-- CORES
--========================================================

local RED = Color3.fromRGB(235, 55, 90)
local DARK = Color3.fromRGB(10, 10, 14)
local CARD = Color3.fromRGB(20, 20, 26)
local MUTED = Color3.fromRGB(145, 145, 155)
local WHITE = Color3.new(1, 1, 1)

--========================================================
-- CONFIGURACOES
--========================================================

local settings = {
	AimEnabled = false,
	AimMethod = "Camera",
	AimKey = Enum.KeyCode.Q,

	ESPEnabled = false,

	FOVEnabled = true,
	FOV = 150,
	FOVColor = RED,

	TargetPart = "Head",
	Priority = "Crosshair",

	VisibleCheck = false,
	IncludeBots = true,

	SmoothingEnabled = true,
	SmoothX = 5,
	SmoothY = 5,

	CurveEnabled = false,
	CurveProfile = "Human Ease-Out",

	PredictionEnabled = true,
	PredictionHeight = 0,
	PredictionForward = 0
}

--========================================================
-- SCREEN GUI
--========================================================

local gui = Instance.new("ScreenGui")
gui.Name = "FlowHub"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 100
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = playerGui

--========================================================
-- JANELA PRINCIPAL
--========================================================

local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.fromOffset(1050, 680)
main.Position = UDim2.new(0.5, -525, 0.5, -340)
main.BackgroundColor3 = DARK
main.BorderSizePixel = 0
main.ClipsDescendants = true
main.Parent = gui

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(80, 35, 48)
mainStroke.Thickness = 1
mainStroke.Parent = main

--========================================================
-- SIDEBAR
--========================================================

local sidebar = Instance.new("Frame")
sidebar.Size = UDim2.new(0, 205, 1, 0)
sidebar.BackgroundColor3 = Color3.fromRGB(13, 13, 18)
sidebar.BorderSizePixel = 0
sidebar.Parent = main

local logo = Instance.new("TextLabel")
logo.Size = UDim2.new(1, -20, 0, 65)
logo.Position = UDim2.fromOffset(12, 20)
logo.BackgroundTransparency = 1
logo.Text = "◉  FLOW HUB"
logo.TextColor3 = RED
logo.Font = Enum.Font.GothamBold
logo.TextSize = 21
logo.Parent = sidebar

local version = Instance.new("TextLabel")
version.Size = UDim2.new(1, -20, 0, 20)
version.Position = UDim2.fromOffset(15, 78)
version.BackgroundTransparency = 1
version.Text = "RED EDITION 3.2"
version.TextColor3 = MUTED
version.Font = Enum.Font.Gotham
version.TextSize = 10
version.Parent = sidebar

local nav = Instance.new("ScrollingFrame")
nav.Size = UDim2.new(1, -12, 1, -145)
nav.Position = UDim2.fromOffset(6, 125)
nav.BackgroundTransparency = 1
nav.BorderSizePixel = 0
nav.ScrollBarThickness = 2
nav.ScrollBarImageColor3 = RED
nav.AutomaticCanvasSize = Enum.AutomaticSize.Y
nav.CanvasSize = UDim2.new()
nav.Parent = sidebar

local navLayout = Instance.new("UIListLayout")
navLayout.Padding = UDim.new(0, 6)
navLayout.Parent = nav

local navPadding = Instance.new("UIPadding")
navPadding.PaddingBottom = UDim.new(0, 8)
navPadding.Parent = nav

local profile = Instance.new("TextLabel")
profile.Size = UDim2.new(1, -16, 0, 48)
profile.Position = UDim2.new(0, 8, 1, -58)
profile.BackgroundColor3 = CARD
profile.Text = "   ●   " .. player.Name .. "\n       FLOW HUB USER"
profile.TextColor3 = WHITE
profile.Font = Enum.Font.Gotham
profile.TextSize = 11
profile.TextXAlignment = Enum.TextXAlignment.Left
profile.Parent = sidebar

Instance.new("UICorner", profile).CornerRadius = UDim.new(0, 9)

--========================================================
-- HEADER
--========================================================

local header = Instance.new("Frame")
header.Size = UDim2.new(1, -220, 0, 65)
header.Position = UDim2.fromOffset(220, 0)
header.BackgroundTransparency = 1
header.Parent = main

local pageIcon = Instance.new("TextLabel")
pageIcon.Size = UDim2.fromOffset(42, 42)
pageIcon.Position = UDim2.fromOffset(10, 11)
pageIcon.BackgroundColor3 = Color3.fromRGB(55, 25, 38)
pageIcon.Text = "◎"
pageIcon.TextColor3 = RED
pageIcon.Font = Enum.Font.GothamBold
pageIcon.TextSize = 25
pageIcon.Parent = header

Instance.new("UICorner", pageIcon).CornerRadius = UDim.new(0, 9)

local pageTitle = Instance.new("TextLabel")
pageTitle.Size = UDim2.new(0, 300, 0, 28)
pageTitle.Position = UDim2.fromOffset(62, 8)
pageTitle.BackgroundTransparency = 1
pageTitle.Text = "Dashboard"
pageTitle.TextColor3 = WHITE
pageTitle.Font = Enum.Font.GothamBold
pageTitle.TextSize = 19
pageTitle.TextXAlignment = Enum.TextXAlignment.Left
pageTitle.Parent = header

local pageSubtitle = Instance.new("TextLabel")
pageSubtitle.Size = UDim2.new(0, 350, 0, 20)
pageSubtitle.Position = UDim2.fromOffset(63, 34)
pageSubtitle.BackgroundTransparency = 1
pageSubtitle.Text = "FLOW HUB RED EDITION"
pageSubtitle.TextColor3 = MUTED
pageSubtitle.Font = Enum.Font.Gotham
pageSubtitle.TextSize = 11
pageSubtitle.TextXAlignment = Enum.TextXAlignment.Left
pageSubtitle.Parent = header

local search = Instance.new("TextBox")
search.Size = UDim2.fromOffset(220, 32)
search.Position = UDim2.new(1, -270, 0, 15)
search.BackgroundColor3 = CARD
search.Text = ""
search.PlaceholderText = "⌕  Search settings..."
search.PlaceholderColor3 = MUTED
search.TextColor3 = WHITE
search.Font = Enum.Font.Code
search.TextSize = 12
search.ClearTextOnFocus = false
search.Parent = header

Instance.new("UICorner", search).CornerRadius = UDim.new(0, 8)

local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(30, 32)
close.Position = UDim2.new(1, -40, 0, 15)
close.BackgroundTransparency = 1
close.Text = "×"
close.TextColor3 = MUTED
close.TextSize = 23
close.Font = Enum.Font.Gotham
close.Parent = header

--========================================================
-- CONTEUDO
--========================================================

local content = Instance.new("ScrollingFrame")
content.Size = UDim2.new(1, -230, 1, -78)
content.Position = UDim2.fromOffset(220, 70)
content.BackgroundTransparency = 1
content.BorderSizePixel = 0
content.ScrollBarThickness = 3
content.ScrollBarImageColor3 = RED
content.CanvasSize = UDim2.new()
content.AutomaticCanvasSize = Enum.AutomaticSize.Y
content.Parent = main

local leftColumn = Instance.new("Frame")
leftColumn.Size = UDim2.new(0.5, -9, 1, 0)
leftColumn.BackgroundTransparency = 1
leftColumn.Parent = content

local rightColumn = Instance.new("Frame")
rightColumn.Size = UDim2.new(0.5, -9, 1, 0)
rightColumn.Position = UDim2.new(0.5, 9, 0, 0)
rightColumn.BackgroundTransparency = 1
rightColumn.Parent = content

local function setupColumn(column)
	local layout = Instance.new("UIListLayout")
	layout.Padding = UDim.new(0, 12)
	layout.SortOrder = Enum.SortOrder.LayoutOrder
	layout.Parent = column

	local padding = Instance.new("UIPadding")
	padding.PaddingBottom = UDim.new(0, 15)
	padding.PaddingTop = UDim.new(0, 5)
	padding.Parent = column
end

setupColumn(leftColumn)
setupColumn(rightColumn)

local function clearColumns()
	for _, column in ipairs({leftColumn, rightColumn}) do
		for _, obj in ipairs(column:GetChildren()) do
			if not obj:IsA("UIListLayout")
				and not obj:IsA("UIPadding") then
				obj:Destroy()
			end
		end
	end
end

--========================================================
-- COMPONENTES
--========================================================

local function makeCard(parent, title, height)
	local card = Instance.new("Frame")
	card.Size = UDim2.new(1, 0, 0, height)
	card.BackgroundColor3 = CARD
	card.BorderSizePixel = 0
	card.Parent = parent

	Instance.new("UICorner", card).CornerRadius = UDim.new(0, 10)

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(48, 40, 48)
	stroke.Transparency = 0.2
	stroke.Parent = card

	local heading = Instance.new("TextLabel")
	heading.Size = UDim2.new(1, -25, 0, 34)
	heading.Position = UDim2.fromOffset(13, 5)
	heading.BackgroundTransparency = 1
	heading.Text = "◎   " .. title
	heading.TextColor3 = WHITE
	heading.Font = Enum.Font.GothamMedium
	heading.TextSize = 14
	heading.TextXAlignment = Enum.TextXAlignment.Left
	heading.Parent = card

	return card
end

local function makeLabel(parent, text, y)
	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -25, 0, 25)
	label.Position = UDim2.fromOffset(13, y)
	label.BackgroundTransparency = 1
	label.Text = text
	label.TextColor3 = WHITE
	label.Font = Enum.Font.Gotham
	label.TextSize = 12
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.Parent = parent
	return label
end

local function makeToggle(parent, text, y, initial, callback)
	makeLabel(parent, text, y)

	local button = Instance.new("TextButton")
	button.Size = UDim2.fromOffset(43, 22)
	button.Position = UDim2.new(1, -60, 0, y + 1)
	button.BackgroundColor3 = initial and RED or Color3.fromRGB(55, 55, 62)
	button.Text = ""
	button.AutoButtonColor = false
	button.Parent = parent

	Instance.new("UICorner", button).CornerRadius = UDim.new(1, 0)

	local dot = Instance.new("Frame")
	dot.Size = UDim2.fromOffset(16, 16)
	dot.Position = initial and UDim2.new(1, -19, 0, 3) or UDim2.fromOffset(3, 3)
	dot.BackgroundColor3 = WHITE
	dot.Parent = button

	Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)

	local enabled = initial

	local function set(value)
		enabled = value

		TweenService:Create(button, TweenInfo.new(0.15), {
			BackgroundColor3 = enabled and RED or Color3.fromRGB(55, 55, 62)
		}):Play()

		TweenService:Create(dot, TweenInfo.new(0.15), {
			Position = enabled and UDim2.new(1, -19, 0, 3)
				or UDim2.fromOffset(3, 3)
		}):Play()

		if callback then
			callback(enabled)
		end
	end

	button.MouseButton1Click:Connect(function()
		set(not enabled)
	end)

	return set
end

local function makeSlider(parent, text, y, minValue, maxValue, initial, callback, decimals)
	makeLabel(parent, text, y)

	local valueLabel = Instance.new("TextLabel")
	valueLabel.Size = UDim2.fromOffset(52, 21)
	valueLabel.Position = UDim2.new(1, -65, 0, y)
	valueLabel.BackgroundColor3 = DARK
	valueLabel.TextColor3 = RED
	valueLabel.Font = Enum.Font.Code
	valueLabel.TextSize = 12
	valueLabel.Parent = parent

	Instance.new("UICorner", valueLabel).CornerRadius = UDim.new(0, 5)

	local bar = Instance.new("TextButton")
	bar.Size = UDim2.new(1, -105, 0, 5)
	bar.Position = UDim2.fromOffset(14, y + 31)
	bar.BackgroundColor3 = Color3.fromRGB(55, 48, 55)
	bar.Text = ""
	bar.AutoButtonColor = false
	bar.Parent = parent

	Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

	local fill = Instance.new("Frame")
	fill.BackgroundColor3 = RED
	fill.BorderSizePixel = 0
	fill.Parent = bar

	Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

	local knob = Instance.new("Frame")
	knob.Size = UDim2.fromOffset(12, 12)
	knob.AnchorPoint = Vector2.new(0.5, 0.5)
	knob.BackgroundColor3 = WHITE
	knob.Parent = bar

	Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

	local value = initial
	local dragging = false

	local function update(newValue)
		value = math.clamp(newValue, minValue, maxValue)

		local percent = (value - minValue) / (maxValue - minValue)

		fill.Size = UDim2.new(percent, 0, 1, 0)
		knob.Position = UDim2.new(percent, 0, 0.5, 0)

		if decimals then
			valueLabel.Text = string.format("%.2f", value)
		else
			valueLabel.Text = tostring(math.floor(value))
		end

		if callback then
			callback(value)
		end
	end

	local function updateFromMouse()
		if bar.AbsoluteSize.X <= 0 then return end

		local percent = math.clamp(
			(UIS:GetMouseLocation().X - bar.AbsolutePosition.X)
				/ bar.AbsoluteSize.X,
			0, 1
		)

		update(minValue + (maxValue - minValue) * percent)
	end

	bar.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = true
			updateFromMouse()
		end
	end)

	UIS.InputChanged:Connect(function(input)
		if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
			updateFromMouse()
		end
	end)

	UIS.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = false
		end
	end)

	update(initial)
end

local function makeDropdown(parent, text, y, options, initial, callback)
	makeLabel(parent, text, y)

	local button = Instance.new("TextButton")
	button.Size = UDim2.fromOffset(150, 27)
	button.Position = UDim2.new(1, -165, 0, y - 2)
	button.BackgroundColor3 = DARK
	button.TextColor3 = WHITE
	button.Text = initial .. "  ▾"
	button.Font = Enum.Font.Gotham
	button.TextSize = 11
	button.Parent = parent

	Instance.new("UICorner", button).CornerRadius = UDim.new(0, 6)

	local index = table.find(options, initial) or 1

	button.MouseButton1Click:Connect(function()
		index += 1

		if index > #options then
			index = 1
		end

		local selected = options[index]
		button.Text = selected .. "  ▾"

		if callback then
			callback(selected)
		end
	end)
end

local function makeKeybind(parent, text, y, initial, callback)
	makeLabel(parent, text, y)

	local button = Instance.new("TextButton")
	button.Size = UDim2.fromOffset(85, 25)
	button.Position = UDim2.new(1, -100, 0, y - 2)
	button.BackgroundColor3 = DARK
	button.TextColor3 = WHITE
	button.Text = initial.Name
	button.Font = Enum.Font.Code
	button.TextSize = 12
	button.Parent = parent

	Instance.new("UICorner", button).CornerRadius = UDim.new(0, 6)

	local waiting = false

	button.MouseButton1Click:Connect(function()
		waiting = true
		button.Text = "Press key"
	end)

	UIS.InputBegan:Connect(function(input)
		if waiting and input.UserInputType == Enum.UserInputType.Keyboard then
			waiting = false
			button.Text = input.KeyCode.Name

			if callback then
				callback(input.KeyCode)
			end
		end
	end)
end

--========================================================
-- FOV VISUAL
--========================================================

local fovCircle = Instance.new("Frame")
fovCircle.Name = "FOVCircle"
fovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
fovCircle.Position = UDim2.fromScale(0.5, 0.5)
fovCircle.Size = UDim2.fromOffset(settings.FOV * 2, settings.FOV * 2)
fovCircle.BackgroundTransparency = 1
fovCircle.Visible = settings.FOVEnabled
fovCircle.Parent = gui

Instance.new("UICorner", fovCircle).CornerRadius = UDim.new(1, 0)

local fovStroke = Instance.new("UIStroke")
fovStroke.Color = settings.FOVColor
fovStroke.Thickness = 1.5
fovStroke.Transparency = 0.15
fovStroke.Parent = fovCircle

--========================================================
-- ESP DE DUMMIES
--========================================================

local espObjects = {}

local function removeESP()
	for target, objects in pairs(espObjects) do
		objects.Highlight:Destroy()
		objects.Billboard:Destroy()
		espObjects[target] = nil
	end
end

local function createESP(target)
	if espObjects[target] then return end
	if not target:IsA("Model") then return end

	local part = target:FindFirstChild("Head", true)
		or target:FindFirstChild("HumanoidRootPart", true)

	if not part or not part:IsA("BasePart") then return end

	local highlight = Instance.new("Highlight")
	highlight.Adornee = target
	highlight.FillColor = RED
	highlight.OutlineColor = Color3.fromRGB(255, 170, 185)
	highlight.FillTransparency = 0.65
	highlight.Parent = gui

	local billboard = Instance.new("BillboardGui")
	billboard.Size = UDim2.fromOffset(150, 35)
	billboard.StudsOffset = Vector3.new(0, 3, 0)
	billboard.AlwaysOnTop = true
	billboard.Adornee = part
	billboard.Parent = gui

	local label = Instance.new("TextLabel")
	label.Size = UDim2.fromScale(1, 1)
	label.BackgroundTransparency = 1
	label.TextColor3 = WHITE
	label.TextStrokeTransparency = 0.2
	label.Font = Enum.Font.GothamBold
	label.TextScaled = true
	label.Text = target.Name
	label.Parent = billboard

	espObjects[target] = {
		Highlight = highlight,
		Billboard = billboard,
		Label = label
	}
end

local function refreshESP()
	if not settings.ESPEnabled then return end

	local validTargets = {}

	for _, target in ipairs(getTrainingTargets()) do
		validTargets[target] = true
		createESP(target)
	end

	for target, objects in pairs(espObjects) do
		if not validTargets[target] then
			objects.Highlight:Destroy()
			objects.Billboard:Destroy()
			espObjects[target] = nil
		end
	end
end

local function setESP(state)
	settings.ESPEnabled = state

	if state then
		refreshESP()
	else
		removeESP()
	end
end

--========================================================
-- ATUALIZACAO AUTOMATICA DO ESP
--========================================================

task.spawn(function()
	while gui.Parent do
		refreshESP()
		task.wait(1)
	end
end)

--========================================================
-- ALVOS DE TREINAMENTO
--========================================================

local function getAimPart(target)
	if target:IsA("Model") then
		if settings.TargetPart == "Head" then
			return target:FindFirstChild("Head", true)
				or target:FindFirstChildWhichIsA("BasePart", true)
		end

		return target:FindFirstChild("HumanoidRootPart", true)
			or target:FindFirstChildWhichIsA("BasePart", true)
	end

	return nil
end

local function isVisible(part)
	if not settings.VisibleCheck then
		return true
	end

	local camera = workspace.CurrentCamera
	if not camera then return false end

	local origin = camera.CFrame.Position
	local direction = part.Position - origin

	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = {player.Character}

	local result = workspace:Raycast(origin, direction, params)

	return result == nil
		or result.Instance == part
		or result.Instance:IsDescendantOf(part.Parent)
end

local function getClosestTarget()
	local camera = workspace.CurrentCamera
	if not camera then return nil end

	local mousePosition = UIS:GetMouseLocation()
	local center = camera.ViewportSize / 2

	local reference = settings.AimMethod == "Mouse"
		and mousePosition
		or center

	local bestTarget
	local bestDistance = math.huge

	for _, target in ipairs(getTrainingTargets()) do
		local part = getAimPart(target)

		if part and isVisible(part) then
			local screenPosition, visible =
				camera:WorldToViewportPoint(part.Position)

			if visible and screenPosition.Z > 0 then
				local screenDistance = (
					Vector2.new(screenPosition.X, screenPosition.Y)
					- reference
				).Magnitude

				local worldDistance = (
					camera.CFrame.Position - part.Position
				).Magnitude

				local comparison = settings.Priority == "Distance"
					and worldDistance
					or screenDistance

				local insideFOV = settings.Priority == "Distance"
					or screenDistance <= settings.FOV

				if insideFOV and comparison < bestDistance then
					bestDistance = comparison
					bestTarget = part
				end
			end
		end
	end

	return bestTarget
end

local function getSmoothAmount()
	local smooth = (settings.SmoothX + settings.SmoothY) / 2

	if not settings.SmoothingEnabled then
		return 1
	end

	local alpha = math.clamp(smooth / 100, 0.01, 1)

	if settings.CurveEnabled then
		if settings.CurveProfile == "Human Ease-Out" then
			alpha = 1 - ((1 - alpha) * (1 - alpha))
		elseif settings.CurveProfile == "Ease-In" then
			alpha = alpha * alpha
		end
	end

	return math.clamp(alpha, 0.01, 1)
end

--========================================================
-- SELECAO DE ALVO DE TREINAMENTO
-- NAO ALTERA A CAMERA OU O DISPARO DO ACS
--========================================================
--========================================================
-- AIM ASSIST DE TREINAMENTO
-- SOMENTE DUMMIES DO WORKSPACE
--========================================================

local selectedTarget = nil

RunService:BindToRenderStep(
	"FlowHubAim",
	Enum.RenderPriority.Last.Value,
	function()
		if not settings.AimEnabled then
			selectedTarget = nil
			return
		end

		local camera = workspace.CurrentCamera
		if not camera then return end

		selectedTarget = getClosestTarget()

		if not selectedTarget then
			return
		end

		local targetPosition = selectedTarget.Position
		local cameraPosition = camera.CFrame.Position

		local desiredCFrame = CFrame.lookAt(
			cameraPosition,
			targetPosition
		)

		local smooth = getSmoothAmount()

		camera.CFrame = camera.CFrame:Lerp(
			desiredCFrame,
			smooth
		)
	end
)
--========================================================
-- AIMBOT PAGE
--========================================================

local function showAimbot()
	local aim = makeCard(leftColumn, "Training Aim Assist", 175)

	makeToggle(aim, "Enabled", 45, settings.AimEnabled, function(value)
		settings.AimEnabled = value
	end)

	makeKeybind(aim, "Hotkey", 82, settings.AimKey, function(key)
		settings.AimKey = key
	end)

	makeDropdown(aim, "Method", 119, {
		"Camera", "Mouse"
	}, settings.AimMethod, function(value)
		settings.AimMethod = value
	end)

	local target = makeCard(leftColumn, "Target", 230)

	makeDropdown(target, "Target part", 45, {
		"Head", "Center"
	}, settings.TargetPart, function(value)
		settings.TargetPart = value
	end)

	makeDropdown(target, "Priority", 80, {
		"Crosshair", "Distance"
	}, settings.Priority, function(value)
		settings.Priority = value
	end)

	makeToggle(target, "Visible check", 119, settings.VisibleCheck, function(value)
		settings.VisibleCheck = value
	end)

	makeToggle(target, "Include bots", 153, settings.IncludeBots, function(value)
		settings.IncludeBots = value
	end)

	local fov = makeCard(leftColumn, "FOV", 175)

	makeSlider(fov, "Radius", 45, 50, 350, settings.FOV, function(value)
		settings.FOV = value
		fovCircle.Size = UDim2.fromOffset(value * 2, value * 2)
	end)

	makeToggle(fov, "Draw FOV", 91, settings.FOVEnabled, function(value)
		settings.FOVEnabled = value
		fovCircle.Visible = value
	end)

	makeToggle(fov, "FOV color: red", 126, true, function(value)
		settings.FOVColor = value and RED or WHITE
		fovStroke.Color = settings.FOVColor
	end)

	local smoothing = makeCard(rightColumn, "Smoothing", 175)

	makeToggle(smoothing, "Enable smoothing", 45, settings.SmoothingEnabled, function(value)
		settings.SmoothingEnabled = value
	end)

	makeSlider(smoothing, "X speed", 82, 1, 100, settings.SmoothX, function(value)
		settings.SmoothX = value
	end)

	makeSlider(smoothing, "Y speed", 125, 1, 100, settings.SmoothY, function(value)
		settings.SmoothY = value
	end)

	local curve = makeCard(rightColumn, "Custom smoothing curve", 410)

	makeToggle(curve, "Enable curve", 45, settings.CurveEnabled, function(value)
		settings.CurveEnabled = value
	end)

	makeDropdown(curve, "Curve profile", 83, {
		"Human Ease-Out", "Linear", "Ease-In"
	}, settings.CurveProfile, function(value)
		settings.CurveProfile = value
	end)

	local graph = Instance.new("Frame")
	graph.Size = UDim2.new(1, -30, 0, 120)
	graph.Position = UDim2.fromOffset(15, 125)
	graph.BackgroundColor3 = DARK
	graph.Parent = curve

	Instance.new("UICorner", graph).CornerRadius = UDim.new(0, 6)

	local graphText = Instance.new("TextLabel")
	graphText.Size = UDim2.new(1, -10, 0, 20)
	graphText.Position = UDim2.fromOffset(5, 5)
	graphText.BackgroundTransparency = 1
	graphText.Text = "TRAINING CURVE PREVIEW"
	graphText.TextColor3 = MUTED
	graphText.Font = Enum.Font.Code
	graphText.TextSize = 9
	graphText.TextXAlignment = Enum.TextXAlignment.Left
	graphText.Parent = graph

	local function drawCurve()
		for _, child in ipairs(graph:GetChildren()) do
			if child.Name == "CurveSegment" then
				child:Destroy()
			end
		end

		local previous = Vector2.new(6, 105)

		for i = 1, 30 do
			local t = i / 30
			local y = 105 - t * 90

			if settings.CurveProfile == "Human Ease-Out" then
				y = 105 - (1 - (1 - t) * (1 - t)) * 90
			elseif settings.CurveProfile == "Ease-In" then
				y = 105 - t * t * 90
			end

			local current = Vector2.new(
				6 + t * (graph.AbsoluteSize.X - 12),
				y
			)

			local difference = current - previous

			local segment = Instance.new("Frame")
			segment.Name = "CurveSegment"
			segment.AnchorPoint = Vector2.new(0, 0.5)
			segment.Position = UDim2.fromOffset(previous.X, previous.Y)
			segment.Size = UDim2.fromOffset(difference.Magnitude, 2)
			segment.Rotation = math.deg(
				math.atan2(difference.Y, difference.X)
			)
			segment.BackgroundColor3 = RED
			segment.BorderSizePixel = 0
			segment.Parent = graph

			previous = current
		end
	end

	graph:GetPropertyChangedSignal("AbsoluteSize"):Connect(drawCurve)
	task.defer(drawCurve)

	makeSlider(curve, "P1 X", 265, 0, 1, 0.25, function(value)
		settings.P1X = value
	end, true)

	makeSlider(curve, "P1 Y", 305, 0, 1, 0.80, function(value)
		settings.P1Y = value
	end, true)

	makeSlider(curve, "P2 X", 345, 0, 1, 0.25, function(value)
		settings.P2X = value
	end, true)

	makeSlider(curve, "P2 Y", 385, 0, 1, 1.00, function(value)
		settings.P2Y = value
	end, true)

	local prediction = makeCard(rightColumn, "Prediction", 155)

	makeToggle(prediction, "Prediction", 45, settings.PredictionEnabled, function(value)
		settings.PredictionEnabled = value
	end)

	makeSlider(prediction, "Height", 82, -10, 10, settings.PredictionHeight, function(value)
		settings.PredictionHeight = value
	end, true)

	makeSlider(prediction, "Forward", 123, -10, 10, settings.PredictionForward, function(value)
		settings.PredictionForward = value
	end, true)
end

--========================================================
-- DASHBOARD
--========================================================

local function showDashboard()
	local status = makeCard(leftColumn, "System Status", 150)

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -25, 0, 85)
	label.Position = UDim2.fromOffset(13, 45)
	label.BackgroundTransparency = 1
	label.Text = "FLOW HUB is running.\nTraining dummies: "
		.. tostring(#getTrainingTargets())
		.. "\nACS compatibility: ACTIVE"
	label.TextColor3 = WHITE
	label.Font = Enum.Font.Gotham
	label.TextSize = 13
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.Parent = status

	local info = makeCard(rightColumn, "Information", 150)

	local infoText = Instance.new("TextLabel")
	infoText.Size = UDim2.new(1, -25, 0, 90)
	infoText.Position = UDim2.fromOffset(13, 42)
	infoText.BackgroundTransparency = 1
	infoText.Text = "FLOW HUB 3.2 RED EDITION\nAutomatic dummy detection.\nACS controls the weapons."
	infoText.TextColor3 = MUTED
	infoText.Font = Enum.Font.Gotham
	infoText.TextSize = 12
	infoText.TextXAlignment = Enum.TextXAlignment.Left
	infoText.Parent = info
end

--========================================================
-- VISUALS
--========================================================

local function showVisuals()
	local card = makeCard(leftColumn, "ESP", 110)

	makeToggle(card, "Enable target ESP", 48, settings.ESPEnabled, setESP)

	local info = makeCard(rightColumn, "Information", 110)

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -25, 0, 55)
	label.Position = UDim2.fromOffset(13, 43)
	label.BackgroundTransparency = 1
	label.Text = "ESP detects training Dummy Models in Workspace."
	label.TextColor3 = MUTED
	label.Font = Enum.Font.Gotham
	label.TextSize = 12
	label.TextWrapped = true
	label.Parent = info
end

--========================================================
-- SETTINGS
--========================================================

local function showSettings()
	local card = makeCard(leftColumn, "Interface", 120)

	makeToggle(card, "Show FOV circle", 48, settings.FOVEnabled, function(value)
		settings.FOVEnabled = value
		fovCircle.Visible = value
	end)

	local second = makeCard(rightColumn, "About", 120)

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -25, 0, 55)
	label.Position = UDim2.fromOffset(13, 43)
	label.BackgroundTransparency = 1
	label.Text = "FLOW HUB 3.2\nRED EDITION"
	label.TextColor3 = MUTED
	label.Font = Enum.Font.Gotham
	label.TextSize = 12
	label.Parent = second
end

local function showComingSoon(page)
	local card = makeCard(leftColumn, page, 120)

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -25, 0, 55)
	label.Position = UDim2.fromOffset(13, 43)
	label.BackgroundTransparency = 1
	label.Text = "This section is ready for future features."
	label.TextColor3 = MUTED
	label.Font = Enum.Font.Gotham
	label.TextSize = 12
	label.Parent = card
end

--========================================================
-- NAVEGACAO
--========================================================

local pages = {
	"Dashboard",
	"Aimbot",
	"Triggerbot",
	"Visuals",
	"Rage",
	"Chat",
	"Assistant",
	"Explorer",
	"Players",
	"Settings"
}

local navButtons = {}

local function showPage(page)
	clearColumns()

	pageTitle.Text = page
	pageSubtitle.Text = "FLOW HUB 3.2  /  " .. string.upper(page)

	if page == "Aimbot" then
		showAimbot()
	elseif page == "Dashboard" then
		showDashboard()
	elseif page == "Visuals" then
		showVisuals()
	elseif page == "Settings" then
		showSettings()
	else
		showComingSoon(page)
	end

	for name, button in pairs(navButtons) do
		local active = name == page

		button.BackgroundColor3 = active
			and Color3.fromRGB(65, 28, 40)
			or CARD

		button.BackgroundTransparency = active and 0 or 1
		button.TextColor3 = active and RED or MUTED
	end

	content.CanvasPosition = Vector2.new(0, 0)
end

local sections = {
	{title = "MAIN", pages = {"Dashboard"}},
	{title = "COMBAT", pages = {"Aimbot", "Triggerbot"}},
	{title = "GENERAL", pages = {"Visuals", "Rage", "Chat", "Assistant"}},
	{title = "TOOLS", pages = {"Explorer", "Players", "Settings"}}
}

for _, section in ipairs(sections) do
	local heading = Instance.new("TextLabel")
	heading.Size = UDim2.new(1, -10, 0, 22)
	heading.BackgroundTransparency = 1
	heading.Text = section.title
	heading.TextColor3 = MUTED
	heading.Font = Enum.Font.Gotham
	heading.TextSize = 9
	heading.TextXAlignment = Enum.TextXAlignment.Left
	heading.Parent = nav

	for _, page in ipairs(section.pages) do
		local button = Instance.new("TextButton")
		button.Size = UDim2.new(1, -5, 0, 38)
		button.BackgroundColor3 = CARD
		button.BackgroundTransparency = 1
		button.Text = "   ◈   " .. page
		button.TextColor3 = MUTED
		button.Font = Enum.Font.GothamMedium
		button.TextSize = 12
		button.TextXAlignment = Enum.TextXAlignment.Left
		button.Parent = nav

		Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

		navButtons[page] = button

		button.MouseButton1Click:Connect(function()
			showPage(page)
		end)
	end
end

--========================================================
-- HOTKEY
--========================================================

UIS.InputBegan:Connect(function(input, processed)
	if processed then return end

	if input.UserInputType == Enum.UserInputType.Keyboard
		and input.KeyCode == settings.AimKey then

		settings.AimEnabled = not settings.AimEnabled
	end
end)

--========================================================
-- BOTAO BURACO NEGRO
--========================================================

local blackHole = Instance.new("TextButton")
blackHole.Name = "BlackHoleButton"
blackHole.Size = UDim2.fromOffset(85, 85)
blackHole.Position = UDim2.new(0, 25, 0.5, -42)
blackHole.BackgroundColor3 = Color3.fromRGB(3, 3, 8)
blackHole.Text = ""
blackHole.Visible = false
blackHole.AutoButtonColor = false
blackHole.Parent = gui

Instance.new("UICorner", blackHole).CornerRadius = UDim.new(1, 0)

local function makeRing(size, rotation, color, thickness)
	local ring = Instance.new("Frame")
	ring.Size = size
	ring.AnchorPoint = Vector2.new(0.5, 0.5)
	ring.Position = UDim2.fromScale(0.5, 0.5)
	ring.Rotation = rotation
	ring.BackgroundTransparency = 1
	ring.Parent = blackHole

	local stroke = Instance.new("UIStroke")
	stroke.Color = color
	stroke.Thickness = thickness
	stroke.Transparency = 0.12
	stroke.Parent = ring

	Instance.new("UICorner", ring).CornerRadius = UDim.new(1, 0)

	return ring
end

local ring1 = makeRing(UDim2.fromOffset(70, 30), -35, WHITE, 3)
local ring2 = makeRing(UDim2.fromOffset(80, 42), -35, RED, 1.5)
local ring3 = makeRing(UDim2.fromOffset(58, 24), -35, Color3.fromRGB(150, 110, 255), 1.5)

local core = Instance.new("Frame")
core.Size = UDim2.fromOffset(35, 35)
core.AnchorPoint = Vector2.new(0.5, 0.5)
core.Position = UDim2.fromScale(0.5, 0.5)
core.BackgroundColor3 = Color3.new(0, 0, 0)
core.Parent = blackHole

Instance.new("UICorner", core).CornerRadius = UDim.new(1, 0)

local coreStroke = Instance.new("UIStroke")
coreStroke.Color = Color3.fromRGB(100, 100, 120)
coreStroke.Parent = core

task.spawn(function()
	while gui.Parent do
		TweenService:Create(ring1, TweenInfo.new(3), {
			Rotation = 325
		}):Play()

		TweenService:Create(ring2, TweenInfo.new(3), {
			Rotation = 325
		}):Play()

		task.wait(3)

		if not gui.Parent then break end

		TweenService:Create(ring1, TweenInfo.new(3), {
			Rotation = -35
		}):Play()

		TweenService:Create(ring2, TweenInfo.new(3), {
			Rotation = -35
		}):Play()

		task.wait(3)
	end
end)

close.MouseButton1Click:Connect(function()
	main.Visible = false
	blackHole.Visible = true
end)

--========================================================
-- ARRASTAR
--========================================================

local dragging = false
local dragTarget
local dragStart
local startPosition
local dragMoved = false

local function beginDrag(input, target)
	dragging = true
	dragTarget = target
	dragStart = input.Position
	startPosition = target.Position
	dragMoved = false
end

pageIcon.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		beginDrag(input, main)
	end
end)

logo.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		beginDrag(input, main)
	end
end)

blackHole.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		beginDrag(input, blackHole)
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and dragTarget
		and input.UserInputType == Enum.UserInputType.MouseMovement then

		local delta = input.Position - dragStart

		if delta.Magnitude > 4 then
			dragMoved = true
		end

		dragTarget.Position = UDim2.new(
			startPosition.X.Scale,
			startPosition.X.Offset + delta.X,
			startPosition.Y.Scale,
			startPosition.Y.Offset + delta.Y
		)
	end
end)

UIS.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		if dragging and dragTarget == blackHole and not dragMoved then
			blackHole.Visible = false
			main.Visible = true
		end

		dragging = false
		dragTarget = nil
	end
end)

--========================================================
-- REDIMENSIONAR
--========================================================

local resizeHandle = Instance.new("TextButton")
resizeHandle.Size = UDim2.fromOffset(25, 25)
resizeHandle.Position = UDim2.new(1, -25, 1, -25)
resizeHandle.BackgroundColor3 = RED
resizeHandle.Text = "◢"
resizeHandle.TextColor3 = WHITE
resizeHandle.Font = Enum.Font.GothamBold
resizeHandle.TextSize = 14
resizeHandle.Parent = main

Instance.new("UICorner", resizeHandle).CornerRadius = UDim.new(0, 5)

local resizing = false
local resizeStart
local startSize

resizeHandle.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		resizing = true
		resizeStart = input.Position
		startSize = main.Size
	end
end)

UIS.InputChanged:Connect(function(input)
	if resizing and input.UserInputType == Enum.UserInputType.MouseMovement then
		local delta = input.Position - resizeStart

		local width = math.clamp(startSize.X.Offset + delta.X, 850, 1400)
		local height = math.clamp(startSize.Y.Offset + delta.Y, 560, 900)

		main.Size = UDim2.fromOffset(width, height)
	end
end)

UIS.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		resizing = false
	end
end)

--========================================================
-- PESQUISA
--========================================================

search:GetPropertyChangedSignal("Text"):Connect(function()
	local query = string.lower(search.Text)

	for name, button in pairs(navButtons) do
		button.Visible = query == ""
			or string.find(string.lower(name), query, 1, true) ~= nil
	end
end)

--========================================================
-- INICIALIZACAO
--========================================================

showPage("Dashboard")

print("FLOW HUB 3.2 RED EDITION LOADED")
print("Training Dummies:", #getTrainingTargets())
print("ACS compatibility mode: ON")
