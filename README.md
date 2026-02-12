-- =========================
-- SERVIÇOS
-- =========================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

-- =========================
-- ESTADOS
-- =========================
local AimbotEnabled = false
local HitboxEnabled = false
local ESPEnabled = true
local TargetLock = nil
local CanLockNext = true

-- Raio-X
local DURACAO = 50
local TRANSPARENCIA_ALVO = 0.7
local RaioXAtivo = false

-- =========================
-- PAINEL
-- =========================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = CoreGui
ScreenGui.Name = "PSX44"

local ToggleButton = Instance.new("TextButton")
ToggleButton.Parent = ScreenGui
ToggleButton.Size = UDim2.new(0,120,0,40)
ToggleButton.Position = UDim2.new(0,20,0,200)
ToggleButton.Text = "PSX44"
ToggleButton.BackgroundColor3 = Color3.fromRGB(30,30,30)
ToggleButton.TextColor3 = Color3.new(1,1,1)
ToggleButton.BorderSizePixel = 0

local Frame = Instance.new("Frame")
Frame.Parent = ScreenGui
Frame.Size = UDim2.new(0,400,0,300)
Frame.Position = UDim2.new(0.5,-200,0.5,-150)
Frame.BackgroundColor3 = Color3.fromRGB(90,90,90)
Frame.Visible = false
Frame.Active = true
Frame.Draggable = true

local TopBar = Instance.new("TextLabel")
TopBar.Parent = Frame
TopBar.Size = UDim2.new(1,0,0,40)
TopBar.BackgroundColor3 = Color3.fromRGB(60,50,50)
TopBar.Text = "🔥PSX44🔥"
TopBar.TextScaled = true
TopBar.TextColor3 = Color3.new(0,0,0)

local function criarBotao(texto,x,y,cor)
	local b = Instance.new("TextButton")
	b.Parent = Frame
	b.Size = UDim2.new(0,120,0,50)
	b.Position = UDim2.new(0,x,0,y)
	b.BackgroundColor3 = cor
	b.Text = texto
	b.TextScaled = true
	b.TextColor3 = Color3.new(0,0,0)
	return b
end

local Botao1 = criarBotao("AIMBOT",40,70,Color3.fromRGB(255,0,0))
local Botao2 = criarBotao("HITBOX",240,70,Color3.fromRGB(255,0,0))
local Botao3 = criarBotao("RAIO-X",40,150,Color3.fromRGB(255,0,0))
local Botao4 = criarBotao("ESP",240,150,Color3.fromRGB(255,0,0))
local Fechar = criarBotao("DESATIVAR",140,230,Color3.fromRGB(0,255,0))

ToggleButton.MouseButton1Click:Connect(function()
	Frame.Visible = true
	ToggleButton.Visible = false
end)

Fechar.MouseButton1Click:Connect(function()
	Frame.Visible = false
	ToggleButton.Visible = true
end)

-- =========================
-- BOTÕES
-- =========================
Botao1.MouseButton1Click:Connect(function()
	AimbotEnabled = not AimbotEnabled
	if not AimbotEnabled then TargetLock = nil end
end)

Botao2.MouseButton1Click:Connect(function()
	HitboxEnabled = not HitboxEnabled
end)

Botao3.MouseButton1Click:Connect(function()
	if RaioXAtivo then return end
	RaioXAtivo = true

	local original = {}
	for _,obj in pairs(workspace:GetDescendants()) do
		if obj:IsA("BasePart") then
			original[obj] = obj.Transparency
			obj.Transparency = TRANSPARENCIA_ALVO
		end
	end

	task.wait(DURACAO)

	for obj,val in pairs(original) do
		if obj and obj.Parent then
			obj.Transparency = val
		end
	end

	RaioXAtivo = false
end)

Botao4.MouseButton1Click:Connect(function()
	ESPEnabled = not ESPEnabled
end)

-- =========================
-- AIMBOT / HITBOX
-- =========================
local function IsVisible(part)
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = {LocalPlayer.Character}
	return not workspace:Raycast(
		Camera.CFrame.Position,
		(part.Position - Camera.CFrame.Position).Unit * 1000,
		params
	)
end

RunService.RenderStepped:Connect(function()
	for _,p in pairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and p.Team ~= LocalPlayer.Team and p.Character then
			local hrp = p.Character:FindFirstChild("HumanoidRootPart")
			local head = p.Character:FindFirstChild("Head")
			local hum = p.Character:FindFirstChild("Humanoid")

			if hrp and hum then
				if HitboxEnabled and hum.Health > 0 then
					hrp.Size = Vector3.new(15,15,15)
					hrp.Transparency = 0.8
				else
					hrp.Size = Vector3.new(2,2,1)
					hrp.Transparency = 1
				end
			end

			if AimbotEnabled and head and hum then
				if TargetLock then
					local h = TargetLock.Parent:FindFirstChild("Humanoid")
					if not (h and h.Health > 0 and IsVisible(TargetLock)) then
						TargetLock = nil
						CanLockNext = false
						task.delay(1,function()
							CanLockNext = true
						end)
					end
				end

				if not TargetLock and CanLockNext and hum.Health > 0 then
					local pos,onScreen = Camera:WorldToScreenPoint(head.Position)
					if onScreen and IsVisible(head) then
						if (Vector2.new(Mouse.X,Mouse.Y) - Vector2.new(pos.X,pos.Y)).Magnitude < 400 then
							TargetLock = head
						end
					end
				end
			end
		end
	end

	if AimbotEnabled and TargetLock then
		Camera.CFrame = CFrame.new(Camera.CFrame.Position, TargetLock.Position)
	end
end)

-- =========================
-- ESP (FUNCIONANDO)
-- =========================
local function CreateBall(player)
	if player == LocalPlayer then return end
	if not player.Character then return end

	local head = player.Character:FindFirstChild("Head")
	if not head then return end
	if head:FindFirstChild("ESP_Premium_Ball") then return end

	local bb = Instance.new("BillboardGui")
	bb.Name = "ESP_Premium_Ball"
	bb.Size = UDim2.new(0,15,0,15)
	bb.AlwaysOnTop = true
	bb.Adornee = head
	bb.Parent = head

	local f = Instance.new("Frame")
	f.Parent = bb
	f.Size = UDim2.new(1,0,1,0)
	f.BorderSizePixel = 0

	if player.Team ~= LocalPlayer.Team then
		f.BackgroundColor3 = Color3.fromRGB(255,0,0)
	else
		f.BackgroundColor3 = Color3.fromRGB(0,0,255)
	end

	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(1,0)
	c.Parent = f
end

task.spawn(function()
	while true do
		for _,p in pairs(Players:GetPlayers()) do
			if p.Character and p.Character:FindFirstChild("Head") then
				local esp = p.Character.Head:FindFirstChild("ESP_Premium_Ball")
				if esp and not ESPEnabled then
					esp:Destroy()
				end
			end

			if ESPEnabled then
				CreateBall(p)
			end
		end
		task.wait(1)
	end
end)
