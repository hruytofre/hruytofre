-- НАСТРОЙКИ
local CORRECT_KEY = "hruytofre-Femboy-lover" -- ← тут твой правильный ключ
local TEXT_TO_COPY = "https://link-target.net/3040899/tql8GVsvZetK" -- что копируется

-- SERVICES
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer

-- GUI
local gui = Instance.new("ScreenGui")
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.fromScale(0.35, 0.3)
frame.Position = UDim2.fromScale(0.5, 0.5)
frame.AnchorPoint = Vector2.new(0.5, 0.5)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.BorderSizePixel = 0
frame.Name = "KeyFrame"

local corner = Instance.new("UICorner", frame)
corner.CornerRadius = UDim.new(0, 12)

-- TITLE
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.fromScale(1, 0.25)
title.BackgroundTransparency = 1
title.Text = "Введите ключ"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBold
title.TextScaled = true

-- TEXTBOX
local box = Instance.new("TextBox", frame)
box.Size = UDim2.fromScale(0.9, 0.2)
box.Position = UDim2.fromScale(0.05, 0.3)
box.PlaceholderText = "Ключ..."
box.Text = ""
box.Font = Enum.Font.Gotham
box.TextScaled = true
box.BackgroundColor3 = Color3.fromRGB(45,45,45)
box.TextColor3 = Color3.new(1,1,1)

Instance.new("UICorner", box).CornerRadius = UDim.new(0, 8)

-- SUBMIT BUTTON
local submit = Instance.new("TextButton", frame)
submit.Size = UDim2.fromScale(0.4, 0.18)
submit.Position = UDim2.fromScale(0.05, 0.6)
submit.Text = "Проверить"
submit.Font = Enum.Font.GothamBold
submit.TextScaled = true
submit.BackgroundColor3 = Color3.fromRGB(70,70,70)
submit.TextColor3 = Color3.new(1,1,1)

Instance.new("UICorner", submit).CornerRadius = UDim.new(0, 8)

-- COPY BUTTON
local copy = Instance.new("TextButton", frame)
copy.Size = UDim2.fromScale(0.4, 0.18)
copy.Position = UDim2.fromScale(0.55, 0.6)
copy.Text = "Копировать"
copy.Font = Enum.Font.GothamBold
copy.TextScaled = true
copy.BackgroundColor3 = Color3.fromRGB(70,70,70)
copy.TextColor3 = Color3.new(1,1,1)

Instance.new("UICorner", copy).CornerRadius = UDim.new(0, 8)

-- STATUS
local status = Instance.new("TextLabel", frame)
status.Size = UDim2.fromScale(1, 0.15)
status.Position = UDim2.fromScale(0, 0.85)
status.BackgroundTransparency = 1
status.Text = ""
status.Font = Enum.Font.Gotham
status.TextScaled = true
status.TextColor3 = Color3.new(1,1,1)

-- COPY LOGIC
copy.MouseButton1Click:Connect(function()
	if setclipboard then
		setclipboard(TEXT_TO_COPY)
	end

	status.Text = "Скопировано!"
	task.delay(1.5, function()
		status.Text = ""
	end)
end)

-- CHECK KEY
submit.MouseButton1Click:Connect(function()
	if box.Text == CORRECT_KEY then
		status.Text = "Ключ верный ✔"
		task.wait(0.8)
		gui:Destroy()

		-- 🔥 ТУТ ТВОЙ КОД ПОСЛЕ ВВОДА КЛЮЧА 🔥
		-- SERVICES
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera
local mouse = player:GetMouse()

-- НАСТРОЙКИ
local aimbotEnabled = false -- T переключает
local aimFriendsEnabled = false -- U переключает
local locking = false
local currentTarget = nil
local SMOOTHNESS = 0.75
local IGNORED_USERID = 787836507

--------------------------------------------------
-- ПОИСК ЦЕЛИ
--------------------------------------------------
local function getClosestEnemy()
	if not aimbotEnabled then return nil end
	local closest
	local shortest = math.huge

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= player
			and plr.UserId ~= IGNORED_USERID
			and (not aimFriendsEnabled or not player:IsFriendsWith(plr.UserId))
			and plr.Character
			and plr.Character:FindFirstChild("HumanoidRootPart") then

			local hum = plr.Character:FindFirstChild("Humanoid")
			if hum and hum.Health > 0 then
				local dist = (plr.Character.HumanoidRootPart.Position - camera.CFrame.Position).Magnitude
				if dist < shortest then
					shortest = dist
					closest = plr.Character
				end
			end
		end
	end

	return closest
end

--------------------------------------------------
-- UI (слева снизу)
--------------------------------------------------
local gui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))
gui.ResetOnSpawn = false

-- Auto Aim
local infoLabelAimbot = Instance.new("TextLabel", gui)
infoLabelAimbot.Size = UDim2.new(0, 200, 0, 25)
infoLabelAimbot.Position = UDim2.new(0, 10, 1, -60)
infoLabelAimbot.BackgroundTransparency = 1
infoLabelAimbot.Font = Enum.Font.GothamBold
infoLabelAimbot.TextSize = 16
infoLabelAimbot.TextXAlignment = Enum.TextXAlignment.Left

-- Aim Friends
local infoLabelFriends = Instance.new("TextLabel", gui)
infoLabelFriends.Size = UDim2.new(0, 200, 0, 25)
infoLabelFriends.Position = UDim2.new(0, 10, 1, -30)
infoLabelFriends.BackgroundTransparency = 1
infoLabelFriends.Font = Enum.Font.GothamBold
infoLabelFriends.TextSize = 16
infoLabelFriends.TextXAlignment = Enum.TextXAlignment.Left

-- Функция обновления текста и цвета
local function updateLabels()
	infoLabelAimbot.Text = "Auto Aim : " .. (aimbotEnabled and "ON" or "OFF")
	infoLabelFriends.Text = "Aim Friends : " .. (aimFriendsEnabled and "ON" or "OFF")
	infoLabelAimbot.TextColor3 = aimbotEnabled and Color3.fromRGB(0,255,0) or Color3.fromRGB(255,0,0)
	infoLabelFriends.TextColor3 = aimFriendsEnabled and Color3.fromRGB(0,255,0) or Color3.fromRGB(255,0,0)
end

-- сразу обновляем текст
updateLabels()

--------------------------------------------------
-- КУРСОР
--------------------------------------------------
local cursor = Instance.new("Frame", gui)
cursor.Size = UDim2.new(0, 5, 0, 5)
cursor.AnchorPoint = Vector2.new(0.5, 0.5)
cursor.BackgroundColor3 = Color3.fromRGB(0, 255, 255)
cursor.BorderSizePixel = 0
cursor.BackgroundTransparency = 0.3
Instance.new("UICorner", cursor).CornerRadius = UDim.new(1,0)
local stroke = Instance.new("UIStroke", cursor)
stroke.Color = Color3.fromRGB(0, 255, 255)
stroke.Thickness = 2
stroke.Transparency = 0.5

TweenService:Create(cursor, TweenInfo.new(0.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true), {Size = UDim2.new(0, 10, 0, 10)}):Play()

RunService.RenderStepped:Connect(function()
	cursor.Position = UDim2.new(0, mouse.X, 0, mouse.Y)
end)

UserInputService.MouseIconEnabled = false

--------------------------------------------------
-- INPUT
--------------------------------------------------
UserInputService.InputBegan:Connect(function(input)
	-- T: Auto Aim
	if input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode == Enum.KeyCode.T then
		aimbotEnabled = not aimbotEnabled
		locking = false
		currentTarget = nil
		updateLabels()
	end

	-- U: Aim Friends
	if input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode == Enum.KeyCode.U then
		aimFriendsEnabled = not aimFriendsEnabled
		updateLabels()
	end

	-- RMB: захват цели
	if input.UserInputType == Enum.UserInputType.MouseButton2 and aimbotEnabled then
		locking = true
		currentTarget = getClosestEnemy()
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton2 then
		locking = false
		currentTarget = nil
	end
end)

--------------------------------------------------
-- AIMBOT
--------------------------------------------------
RunService.RenderStepped:Connect(function()
	if aimbotEnabled and locking and currentTarget and currentTarget:FindFirstChild("HumanoidRootPart") then
		camera.CFrame = camera.CFrame:Lerp(
			CFrame.new(camera.CFrame.Position, currentTarget.HumanoidRootPart.Position),
			SMOOTHNESS
		)
	end
end)


	else
		status.Text = "Неверный ключ ❌"
	end
end)
