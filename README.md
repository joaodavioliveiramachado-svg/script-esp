-- Roblox ESP Test Tool (Educational Use Only)
local PlayerService = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = PlayerService.LocalPlayer

-- Configurações de Cores
local ENEMY_COLOR = Color3.fromRGB(255, 0, 0) -- Vermelho
local TEAM_COLOR = Color3.fromRGB(0, 255, 0)  -- Verde

-- Criando a Interface (GUI)
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local ToggleButton = Instance.new("TextButton")

ScreenGui.Name = "AntiCheatTestGUI"
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

MainFrame.Size = UDim2.new(0, 200, 0, 100)
MainFrame.Position = UDim2.new(0.05, 0, 0.4, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.BorderSizePixel = 2
MainFrame.Parent = ScreenGui

Title.Size = UDim2.new(1, 0, 0.4, 0)
Title.Text = "ESP Detector Test"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.BackgroundTransparency = 1
Title.Parent = MainFrame

ToggleButton.Size = UDim2.new(0.8, 0, 0.4, 0)
ToggleButton.Position = UDim2.new(0.1, 0, 0.5, 0)
ToggleButton.Text = "ESP: OFF"
ToggleButton.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
ToggleButton.TextColor3 = Color3.new(1, 1, 1)
ToggleButton.Parent = MainFrame

local espEnabled = false

-- Função para criar o Highlight
local function createESP(player)
	if player == LocalPlayer then return end
	
	local function updateHighlight()
		local character = player.Character
		if character then
			local highlight = character:FindFirstChild("TestHighlight") or Instance.new("Highlight")
			highlight.Name = "TestHighlight"
			highlight.Parent = character
			highlight.Enabled = espEnabled
			
			-- Team Check Logic
			if player.Team == LocalPlayer.Team then
				highlight.FillColor = TEAM_COLOR
			else
				highlight.FillColor = ENEMY_COLOR
			end
			
			highlight.OutlineTransparency = 0
			highlight.FillTransparency = 0.5
		end
	end

	player.CharacterAdded:Connect(updateHighlight)
	updateHighlight()
end

-- Gerenciar Jogadores
for _, player in pairs(PlayerService:GetPlayers()) do
	createESP(player)
end
PlayerService.PlayerAdded:Connect(createESP)

-- Lógica do Botão
ToggleButton.MouseButton1Click:Connect(function()
	espEnabled = not espEnabled
	ToggleButton.Text = espEnabled and "ESP: ON" or "ESP: OFF"
	ToggleButton.BackgroundColor3 = espEnabled and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(150, 0, 0)
	
	-- Atualizar todos os existentes
	for _, p in pairs(PlayerService:GetPlayers()) do
		if p.Character and p.Character:FindFirstChild("TestHighlight") then
			p.Character.TestHighlight.Enabled = espEnabled
		end
	end
end)
