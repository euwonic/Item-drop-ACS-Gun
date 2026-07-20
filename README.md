local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

-- 1. Criar a Interface Gráfica (ScreenGui)
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ACS_PickupGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- Frame Principal
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 200, 0, 100)
mainFrame.Position = UDim2.new(0.5, -100, 0.5, -50)
mainFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
mainFrame.BorderSizePixel = 0
mainFrame.Parent = screenGui

local uiCorner = Instance.new("UICorner")
uiCorner.CornerRadius = UDim.new(0, 8)
uiCorner.Parent = mainFrame

-- Título
local titleLabel = Instance.new("TextLabel")
titleLabel.Name = "Title"
titleLabel.Size = UDim2.new(1, 0, 0, 30)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "ACS Arma Coletor by FederalBruno"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextSize = 14
titleLabel.Font = Enum.Font.SourceSansBold
titleLabel.Parent = mainFrame

-- Botão de Coleta
local actionButton = Instance.new("TextButton")
actionButton.Name = "ActionButton"
actionButton.Size = UDim2.new(0.8, 0, 0, 40)
actionButton.Position = UDim2.new(0.1, 0, 0.45, 0)
actionButton.BackgroundColor3 = Color3.fromRGB(0, 120, 215)
actionButton.Text = "Coletar: DESLIGADO"
actionButton.TextColor3 = Color3.fromRGB(255, 255, 255)
actionButton.TextSize = 14
actionButton.Font = Enum.Font.SourceSans
actionButton.Parent = mainFrame

local buttonCorner = Instance.new("UICorner")
buttonCorner.CornerRadius = UDim.new(0, 6)
buttonCorner.Parent = actionButton

---
-- 2. Sistema para Arrastar o Gui (Drag System)
---
local dragging = false
local dragInput, dragStart, startPos

local function update(input)
	local delta = input.Position - dragStart
	mainFrame.Position = UDim2.new(
		startPos.X.Scale,
		startPos.X.Offset + delta.X,
		startPos.Y.Scale,
		startPos.Y.Offset + delta.Y
	)
end

mainFrame.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

mainFrame.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if input == dragInput and dragging then
		update(input)
	end
end)

---
-- 3. Lógica do Loop de Coleta (Toggle)
---
local isCollecting = false

local function toggleCollection()
	isCollecting = not isCollecting

	if isCollecting then
		-- Atualiza o visual do botão quando ligado
		actionButton.Text = "Coletar: LIGADO"
		actionButton.BackgroundColor3 = Color3.fromRGB(40, 167, 69)

		-- Inicia a rotina de busca contínua
		task.spawn(function()
			while isCollecting do
				local acsWorkspace = workspace:FindFirstChild("ACS_WorkSpace")
				if acsWorkspace then
					local droppedGuns = acsWorkspace:FindFirstChild("DroppedGuns")
					if droppedGuns then
						for _, descendant in ipairs(droppedGuns:GetDescendants()) do
							if descendant:IsA("ClickDetector") then
								if typeof(fireclickdetector) == "function" then
									fireclickdetector(descendant)
								end
							end
						end
					end
				end
				-- Intervalo entre cada varredura (ajuste se necessário)
				task.wait(0.5)
			end
		end)
	else
		-- Atualiza o visual do botão quando desligado
		actionButton.Text = "Coletar: DESLIGADO"
		actionButton.BackgroundColor3 = Color3.fromRGB(0, 120, 215)
	end
end

actionButton.MouseButton1Click:Connect(toggleCollection)
