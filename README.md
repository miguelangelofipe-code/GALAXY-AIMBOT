-- [[ GALAXY HUB - VERSÃO ORIGINAL RESTAURADA + SLIDER DE DISTÂNCIA ]] --
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")

if CoreGui:FindFirstChild("GalaxyHub") then
	CoreGui.GalaxyHub:Destroy()
end

local GalaxyHub = Instance.new("ScreenGui")
GalaxyHub.Name = "GalaxyHub"
GalaxyHub.Parent = CoreGui
GalaxyHub.ResetOnSpawn = false

local Theme = {
	Background = Color3.fromRGB(10, 14, 22),
	Sidebar = Color3.fromRGB(6, 9, 15),
	Accent = Color3.fromRGB(0, 145, 255),
	TextMain = Color3.fromRGB(255, 255, 255),
	TextDark = Color3.fromRGB(110, 125, 145),
	Card = Color3.fromRGB(16, 22, 34),
	Border = Color3.fromRGB(25, 35, 55)
}

_G.GalaxyConfig = {
	Aimbot = { Enabled = false, TeamCheck = true, Smooth = 5, FOV = 150, TargetPart = "Head", MaxDistance = 500 },
	Visuals = { Boxes = false, Names = false, FOVCircle = false },
	Misc = { PotatoGraphics = false }
}

local function AddCorner(parent, radius)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, radius or 14)
	c.Parent = parent
end

-- INTRODUÇÃO PADRÃO
local IntroFrame = Instance.new("Frame")
IntroFrame.Size = UDim2.new(1, 0, 1, 0)
IntroFrame.BackgroundColor3 = Color3.fromRGB(5, 7, 12)
IntroFrame.BackgroundTransparency = 0.2
IntroFrame.ZIndex = 10
IntroFrame.Parent = GalaxyHub

local IntroText = Instance.new("TextLabel")
IntroText.Size = UDim2.new(1, 0, 1, 0)
IntroText.Text = "GALAXY SCRIPT"
IntroText.Font = Enum.Font.GothamBold
IntroText.TextSize = 55
IntroText.TextColor3 = Theme.Accent
IntroText.BackgroundTransparency = 1
IntroText.ZIndex = 11
IntroText.Parent = IntroFrame

task.spawn(function()
	task.wait(1.5)
	TweenService:Create(IntroFrame, TweenInfo.new(0.5), {BackgroundTransparency = 1}):Play()
	TweenService:Create(IntroText, TweenInfo.new(0.5), {TextTransparency = 1}):Play()
	task.wait(0.5)
	IntroFrame:Destroy()
end)

-- ==========================================
-- ENGINE DO AIMBOT ORIGINAL + FILTRO LONJURA
-- ==========================================
local FOVCircleDrawing = Drawing.new("Circle")
FOVCircleDrawing.Thickness = 1.5
FOVCircleDrawing.Color = Theme.Accent
FOVCircleDrawing.Filled = false
FOVCircleDrawing.Transparency = 1
FOVCircleDrawing.Visible = false

local function GetClosestPlayer()
	local Target = nil
	local ShortestDistance = math.huge

	for _, player in pairs(Players:GetPlayers()) do
		if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
			if _G.GalaxyConfig.Aimbot.TeamCheck and player.Team == LocalPlayer.Team then continue end
			
			-- Verificação de distância máxima (Lonjura)
			local MagnitudeDistance = (LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")) and (LocalPlayer.Character.HumanoidRootPart.Position - player.Character.HumanoidRootPart.Position).Magnitude or 0
			if MagnitudeDistance > _G.GalaxyConfig.Aimbot.MaxDistance then continue end

			local Pos, OnScreen = Camera:WorldToViewportPoint(player.Character.HumanoidRootPart.Position)
			if OnScreen then
				local Distance = (Vector2.new(Pos.X, Pos.Y) - Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)).Magnitude
				if Distance <= _G.GalaxyConfig.Aimbot.FOV and Distance < ShortestDistance then
					Target = player
					ShortestDistance = Distance
				end
			end
		end
	end
	return Target
end

RunService.RenderStepped:Connect(function()
	FOVCircleDrawing.Radius = _G.GalaxyConfig.Aimbot.FOV
	FOVCircleDrawing.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
	FOVCircleDrawing.Visible = _G.GalaxyConfig.Visuals.FOVCircle
	
	if _G.GalaxyConfig.Aimbot.Enabled then
		local ClosestPlayer = GetClosestPlayer()
		if ClosestPlayer and ClosestPlayer.Character then
			local partName = _G.GalaxyConfig.Aimbot.TargetPart
			
			if partName == "Neck" and not ClosestPlayer.Character:FindFirstChild("Neck") then
				partName = "Head"
			elseif partName == "UpperTorso" and not ClosestPlayer.Character:FindFirstChild("UpperTorso") then
				partName = "Torso"
			end

			if ClosestPlayer.Character:FindFirstChild(partName) then
				local TargetCFrame = CFrame.new(Camera.CFrame.Position, ClosestPlayer.Character[partName].Position)
				Camera.CFrame = Camera.CFrame:Lerp(TargetCFrame, 1 / _G.GalaxyConfig.Aimbot.Smooth)
			end
		end
	end
end)

-- ==========================================
-- ENGINE DE ESP ORIGINAL (NÃO MODIFICADA)
-- ==========================================
local function CreateESP(player)
	local Box = Drawing.new("Square")
	Box.Visible = false
	Box.Color = Theme.Accent
	Box.Thickness = 1.5
	Box.Filled = false

	local NameTag = Drawing.new("Text")
	NameTag.Visible = false
	NameTag.Color = Theme.TextMain
	NameTag.Size = 14
	NameTag.Center = true
	NameTag.Outline = true

	local Updater
	Updater = RunService.RenderStepped:Connect(function()
		if player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
			if _G.GalaxyConfig.Aimbot.TeamCheck and player.Team == LocalPlayer.Team then
				Box.Visible = false
				NameTag.Visible = false
				return
			end

			local RootPart = player.Character.HumanoidRootPart
			local Pos, OnScreen = Camera:WorldToViewportPoint(RootPart.Position)

			if OnScreen then
				local CamDist = (Camera.CFrame.Position - RootPart.Position).Magnitude
				local Width = 1000 / CamDist
				local Height = 1400 / CamDist

				if _G.GalaxyConfig.Visuals.Boxes then
					Box.Size = Vector2.new(Width, Height)
					Box.Position = Vector2.new(Pos.X - Width / 2, Pos.Y - Height / 2)
					Box.Visible = true
				else
					Box.Visible = false
				end

				if _G.GalaxyConfig.Visuals.Names then
					NameTag.Position = Vector2.new(Pos.X, (Pos.Y - Height / 2) - 18)
					NameTag.Text = player.Name .. " [" .. math.floor(player.Character.Humanoid.Health) .. "]"
					NameTag.Visible = true
				else
					NameTag.Visible = false
				end
			else
				Box.Visible = false
				NameTag.Visible = false
			end
		else
			Box.Visible = false
			NameTag.Visible = false
			if not Players:FindFirstChild(player.Name) then
				Box:Remove()
				NameTag:Remove()
				Updater:Disconnect()
			end
		end
	end)
end

for _, p in pairs(Players:GetPlayers()) do
	if p ~= LocalPlayer then CreateESP(p) end
end
Players.PlayerAdded:Connect(function(p)
	if p ~= LocalPlayer then CreateESP(p) end
end)

-- ==========================================
-- PAINEL PRINCIPAL (ESTRUTURA ORIGINAL)
-- ==========================================
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 540, 0, 350)
MainFrame.Position = UDim2.new(0.5, -270, 0.5, -175)
MainFrame.BackgroundColor3 = Theme.Background
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Parent = GalaxyHub
AddCorner(MainFrame, 16)

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Theme.Border
MainStroke.Thickness = 1.5
MainStroke.Parent = MainFrame

local TopTitle = Instance.new("TextLabel")
TopTitle.Size = UDim2.new(1, -120, 0, 25)
TopTitle.Position = UDim2.new(0, 100, 0, 8)
TopTitle.Text = "GALAXY SCRIPT"
TopTitle.Font = Enum.Font.GothamBold
TopTitle.TextSize = 16
TopTitle.TextColor3 = Theme.Accent
TopTitle.TextXAlignment = Enum.TextXAlignment.Left
TopTitle.BackgroundTransparency = 1
TopTitle.Parent = MainFrame

local FooterText = Instance.new("TextLabel")
FooterText.Size = UDim2.new(1, -100, 0, 20)
FooterText.Position = UDim2.new(0, 100, 1, -22)
FooterText.Text = "Galaxy script - todos os direitos reservados"
FooterText.Font = Enum.Font.GothamMedium
FooterText.TextSize = 10
FooterText.TextColor3 = Theme.TextDark
FooterText.TextXAlignment = Enum.TextXAlignment.Center
FooterText.BackgroundTransparency = 1
FooterText.Parent = MainFrame

local MinimizedBall = Instance.new("TextButton")
MinimizedBall.Name = "MinimizedBall"
MinimizedBall.Size = UDim2.new(0, 50, 0, 50)
MinimizedBall.BackgroundColor3 = Theme.Sidebar
MinimizedBall.Text = "G"
MinimizedBall.Font = Enum.Font.GothamBold
MinimizedBall.TextSize = 22
MinimizedBall.TextColor3 = Theme.Accent
MinimizedBall.Visible = false
MinimizedBall.Active = true
MinimizedBall.Parent = GalaxyHub
AddCorner(MinimizedBall, 25)

local BallStroke = Instance.new("UIStroke")
BallStroke.Color = Theme.Accent
BallStroke.Thickness = 2
BallStroke.Parent = MinimizedBall

local function MakeDraggable(frame)
	local dragToggle, dragStart, startPos
	frame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragToggle = true
			dragStart = input.Position
			startPos = frame.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then dragToggle = false end
			end)
		end
	end)
	frame.InputChanged:Connect(function(input)
		if dragToggle and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - dragStart
			frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end)
end
MakeDraggable(MainFrame)
MakeDraggable(MinimizedBall)

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 24, 0, 24)
CloseBtn.Position = UDim2.new(1, -32, 0, 8)
CloseBtn.BackgroundColor3 = Color3.fromRGB(230, 70, 70)
CloseBtn.Text = "-"
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextColor3 = Theme.TextMain
CloseBtn.Parent = MainFrame
AddCorner(CloseBtn, 12)

CloseBtn.MouseButton1Click:Connect(function()
	MainFrame.Visible = false
	MinimizedBall.Position = UDim2.new(0.5, -25, 0.5, -25)
	MinimizedBall.Visible = true
end)

MinimizedBall.MouseButton1Click:Connect(function()
	MinimizedBall.Visible = false
	MainFrame.Visible = true
end)

local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0, 85, 1, 0)
Sidebar.BackgroundColor3 = Theme.Sidebar
Sidebar.BorderSizePixel = 0
Sidebar.Parent = MainFrame
AddCorner(Sidebar, 16)

local SideList = Instance.new("UIListLayout")
SideList.Parent = Sidebar
SideList.HorizontalAlignment = Enum.HorizontalAlignment.Center
SideList.Padding = UDim.new(0, 8)

local TopSpacer = Instance.new("Frame")
TopSpacer.Size = UDim2.new(1, 0, 0, 10)
TopSpacer.BackgroundTransparency = 1
TopSpacer.Parent = Sidebar

local ContentContainer = Instance.new("Frame")
ContentContainer.Size = UDim2.new(1, -110, 1, -65)
ContentContainer.Position = UDim2.new(0, 100, 0, 40)
ContentContainer.BackgroundTransparency = 1
ContentContainer.ClipsDescendants = true
ContentContainer.Parent = MainFrame

local Pages = {}
local TabButtons = {}

local function CreateTab(name, icon, order)
	local Page = Instance.new("ScrollingFrame")
	Page.Name = name .. "Page"
	Page.Size = UDim2.new(1, 0, 1, 0)
	Page.Position = UDim2.new(0, 0, -2, 0)
	Page.BackgroundTransparency = 1
	Page.ScrollBarThickness = 0
	Page.BorderSizePixel = 0
	Page.Parent = ContentContainer
	
	local Layout = Instance.new("UIListLayout")
	Layout.SortOrder = Enum.SortOrder.LayoutOrder
	Layout.Padding = UDim.new(0, 6)
	Layout.Parent = Page
	
	Layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
		Page.CanvasSize = UDim2.new(0, 0, 0, Layout.AbsoluteContentSize.Y + 10)
	end)
	
	Pages[name] = Page

	local Btn = Instance.new("TextButton")
	Btn.Size = UDim2.new(0, 75, 0, 55)
	Btn.BackgroundTransparency = 1
	Btn.Text = ""
	Btn.LayoutOrder = order
	Btn.Parent = Sidebar
	AddCorner(Btn, 12)

	local IconLbl = Instance.new("TextLabel")
	IconLbl.Size = UDim2.new(1, 0, 0, 32)
	IconLbl.Text = icon
	IconLbl.Font = Enum.Font.GothamBold
	IconLbl.TextSize = 20
	IconLbl.TextColor3 = Theme.TextDark
	IconLbl.BackgroundTransparency = 1
	IconLbl.Parent = Btn

	local TextLbl = Instance.new("TextLabel")
	TextLbl.Size = UDim2.new(1, 0, 0, 18)
	TextLbl.Position = UDim2.new(0, 0, 0, 30)
	TextLbl.Text = name
	TextLbl.Font = Enum.Font.GothamMedium
	TextLbl.TextSize = 10
	TextLbl.TextColor3 = Theme.TextDark
	TextLbl.BackgroundTransparency = 1
	TextLbl.Parent = Btn

	Btn.MouseButton1Click:Connect(function()
		for tName, tPage in pairs(Pages) do
			if tName == name then
				tPage.Position = UDim2.new(0, 0, 0, 0)
				TabButtons[tName].Icon.TextColor3 = Theme.Accent
				TabButtons[tName].Text.TextColor3 = Theme.TextMain
				TabButtons[tName].Btn.BackgroundColor3 = Theme.Card
				TabButtons[tName].Btn.BackgroundTransparency = 0
			else
				tPage.Position = UDim2.new(0, 0, -2, 0)
				TabButtons[tName].Icon.TextColor3 = Theme.TextDark
				TabButtons[tName].Text.TextColor3 = Theme.TextDark
				TabButtons[tName].Btn.BackgroundTransparency = 1
			end
		end
	end)

	TabButtons[name] = {Btn = Btn, Icon = IconLbl, Text = TextLbl}
	return Page
end

local AimbotPage = CreateTab("Aimbot", "🎯", 1)
local VisualsPage = CreateTab("Visuals", "👁", 2)
local MiscPage = CreateTab("Misc", "📦", 3)

-- COMPONENTES DA INTERFACE
local function AddCheckbox(page, section, configKey, text, default, callback)
	local Frame = Instance.new("Frame")
	Frame.Size = UDim2.new(1, -5, 0, 38)
	Frame.BackgroundColor3 = Theme.Card
	Frame.Parent = page
	AddCorner(Frame, 10)

	local Box = Instance.new("TextButton")
	Box.Size = UDim2.new(0, 20, 0, 20)
	Box.Position = UDim2.new(0, 12, 0.5, -10)
	Box.BackgroundColor3 = _G.GalaxyConfig[section][configKey] and Theme.Accent or Color3.fromRGB(20, 25, 35)
	Box.Text = _G.GalaxyConfig[section][configKey] and "✓" or ""
	Box.Font = Enum.Font.GothamBold
	Box.TextColor3 = Theme.TextMain
	Box.Parent = Frame
	AddCorner(Box, 6)

	local Label = Instance.new("TextButton")
	Label.Size = UDim2.new(1, -45, 1, 0)
	Label.Position = UDim2.new(0, 45, 0, 0)
	Label.Text = text
	Label.Font = Enum.Font.GothamMedium
	Label.TextColor3 = Theme.TextMain
	Label.TextSize = 13
	Label.TextXAlignment = Enum.TextXAlignment.Left
	Label.BackgroundTransparency = 1
	Label.Parent = Frame

	local function toggle()
		local state = not _G.GalaxyConfig[section][configKey]
		_G.GalaxyConfig[section][configKey] = state
		Box.BackgroundColor3 = state and Theme.Accent or Color3.fromRGB(20, 25, 35)
		Box.Text = state and "✓" or ""
		if callback then callback(state) end
	end
	Box.MouseButton1Click:Connect(toggle)
	Label.MouseButton1Click:Connect(toggle)
end

local function AddSlider(page, section, configKey, text, min, max, default)
	local Frame = Instance.new("Frame")
	Frame.Size = UDim2.new(1, -5, 0, 52)
	Frame.BackgroundColor3 = Theme.Card
	Frame.Parent = page
	AddCorner(Frame, 10)

	local Label = Instance.new("TextLabel")
	Label.Size = UDim2.new(1, -20, 0, 24)
	Label.Position = UDim2.new(0, 12, 0, 4)
	Label.Text = text .. ": <font color='rgb(0, 145, 255)'>" .. tostring(default) .. "</font>"
	Label.RichText = true
	Label.Font = Enum.Font.GothamMedium
	Label.TextColor3 = Theme.TextMain
	Label.TextSize = 12
	Label.TextXAlignment = Enum.TextXAlignment.Left
	Label.BackgroundTransparency = 1
	Label.Parent = Frame

	local Track = Instance.new("TextButton")
	Track.Size = UDim2.new(1, -24, 0, 5)
	Track.Position = UDim2.new(0, 12, 0, 36)
	Track.BackgroundColor3 = Color3.fromRGB(20, 25, 35)
	Track.Text = ""
	Track.Parent = Frame
	AddCorner(Track, 3)

	local Fill = Instance.new("Frame")
	local pct = (default - min) / (max - min)
	Fill.Size = UDim2.new(pct, 0, 1, 0)
	Fill.BackgroundColor3 = Theme.Accent
	Fill.Parent = Track
	AddCorner(Fill, 3)

	local Knob = Instance.new("Frame")
	Knob.Size = UDim2.new(0, 14, 0, 14)
	Knob.Position = UDim2.new(pct, -7, 0.5, -7)
	Knob.BackgroundColor3 = Theme.Accent
	Knob.Parent = Track
	AddCorner(Knob, 7)

	local sliding = false
	local function updateSlider(input)
		local off = math.clamp(input.Position.X - Track.AbsolutePosition.X, 0, Track.AbsoluteSize.X)
		local newPct = off / Track.AbsoluteSize.X
		local val = math.floor(min + (newPct * (max - min)))
		Label.Text = text .. ": <font color='rgb(0, 145, 255)'>" .. tostring(val) .. "</font>"
		Fill.Size = UDim2.new(newPct, 0, 1, 0)
		Knob.Position = UDim2.new(newPct, -7, 0.5, -7)
		_G.GalaxyConfig[section][configKey] = val
	end

	Track.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			sliding = true; updateSlider(input)
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if sliding and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			updateSlider(input)
		end
	end)
	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then sliding = false end
	end)
end

-- CONFIGURAÇÕES DA ABA AIMBOT
AddCheckbox(AimbotPage, "Aimbot", "Enabled", "Ativar Aimbot", false)
AddCheckbox(AimbotPage, "Aimbot", "TeamCheck", "Ignorar Meu Time (Team Check)", true)
AddSlider(AimbotPage, "Aimbot", "Smooth", "Suavidade (Smooth)", 1, 30, 5)
AddSlider(AimbotPage, "Aimbot", "FOV", "Raio do FOV (Tamanho do Círculo)", 30, 500, 150)
AddSlider(AimbotPage, "Aimbot", "MaxDistance", "Distância Máxima do Alvo (Lonjura)", 50, 2000, 500)

-- SELETOR DE MEMBROS ORIGINAL
local SelectorFrame = Instance.new("Frame")
SelectorFrame.Size = UDim2.new(1, -5, 0, 55)
SelectorFrame.BackgroundColor3 = Theme.Card
SelectorFrame.Parent = AimbotPage
AddCorner(SelectorFrame, 10)

local SelectorLabel = Instance.new("TextLabel")
SelectorLabel.Size = UDim2.new(1, 0, 0, 20)
SelectorLabel.Position = UDim2.new(0, 12, 0, 4)
SelectorLabel.Text = "Mirar em (Membro do Corpo):"
SelectorLabel.Font = Enum.Font.GothamMedium
SelectorLabel.TextColor3 = Theme.TextDark
SelectorLabel.TextSize = 11
SelectorLabel.TextXAlignment = Enum.TextXAlignment.Left
SelectorLabel.BackgroundTransparency = 1
SelectorLabel.Parent = SelectorFrame

local Parts = {{"CABEÇA", "Head"}, {"PESCOÇO", "Neck"}, {"PEITO", "UpperTorso"}}
local PartButtons = {}

for i, data in ipairs(Parts) do
	local PBtn = Instance.new("TextButton")
	PBtn.Size = UDim2.new(0.3, -6, 0, 24)
	PBtn.Position = UDim2.new((i-1)*0.33 + 0.03, 0, 0, 25)
	PBtn.BackgroundColor3 = (_G.GalaxyConfig.Aimbot.TargetPart == data[2]) and Theme.Accent or Color3.fromRGB(25, 35, 55)
	PBtn.Text = data[1]
	PBtn.Font = Enum.Font.GothamBold
	PBtn.TextSize = 11
	PBtn.TextColor3 = Theme.TextMain
	PBtn.Parent = SelectorFrame
	AddCorner(PBtn, 6)
	
	PBtn.MouseButton1Click:Connect(function()
		_G.GalaxyConfig.Aimbot.TargetPart = data[2]
		for name, button in pairs(PartButtons) do
			button.BackgroundColor3 = (name == data[2]) and Theme.Accent or Color3.fromRGB(25, 35, 55)
		end
	end)
	PartButtons[data[2]] = PBtn
end

-- CONFIGURAÇÕES DA ABA VISUALS
AddCheckbox(VisualsPage, "Visuals", "FOVCircle", "Mostrar Círculo do FOV", false)
AddCheckbox(VisualsPage, "Visuals", "Boxes", "Mostrar Caixas (ESP Boxes)", false)
AddCheckbox(VisualsPage, "Visuals", "Names", "Mostrar Nomes (ESP Names)", false)

-- CONFIGURAÇÕES DA ABA MISC (POTATO GRAPHICS)
AddCheckbox(MiscPage, "Misc", "PotatoGraphics", "Gráfico de Massinha ULTRA (Boost FPS)", false, function(state)
	if state then
		Lighting.GlobalShadows = false
		Lighting.FogEnd = 9e9
		for _, effect in pairs(Lighting:GetChildren()) do
			if effect:IsA("PostEffect") or effect:IsA("Bloom") or effect:IsA("Blur") or effect:IsA("ColorCorrectionEffect") or effect:IsA("SunRaysEffect") then
				effect.Enabled = false
			end
		end
		for _, obj in pairs(workspace:GetDescendants()) do
			if obj:IsA("Texture") or obj:IsA("Decal") or obj:IsA("Sky") then
				obj:Destroy()
			elseif obj:IsA("MeshPart") then
				obj.TextureID = ""
				obj.Material = Enum.Material.SmoothPlastic
			elseif obj:IsA("Part") or obj:
