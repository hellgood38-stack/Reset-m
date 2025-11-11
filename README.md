-- Fixed Robust Auto Reset & Click Script with Watchdog and Safe GUI init
-- Sequence: Kill -> Click -> Wait Respawn -> Repeat
-- Auto-start, recovery (Stop->Start), safe GUI creation

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local VIM = game:GetService("VirtualInputManager")
local player = Players.LocalPlayer

-- ====== ПАРАМЕТРЫ ======
local running = false
local cycleCount = 0
local resetInterval = 0.5
local clickOffsetY = -0.45
local respawnTimeout = 12
local watchdogTimeout = 5
local watchdogCheckInterval = 1
local maxRecoveryAttempts = 6
-- =======================

-- Защитная функция для pcall-логов (необязательно)
local function safePcall(f, ...)
	local ok, res = pcall(f, ...)
	return ok, res
end

-- ====== GUI (создаём в защищённом контексте) ======
local screenGui, frame, shadow, title, statusLabel, buttonHolder
local startBtn, stopBtn, hideBtn
local sliderFrame, sliderButton, sliderLabel
local minVal, maxVal = 0.1, 3 -- объявляем ДО использования

safePcall(function()
	local success
	-- player.PlayerGui может быть готов не сразу — ждём
	local playerGui = player:WaitForChild("PlayerGui")

	screenGui = Instance.new("ScreenGui")
	screenGui.Name = "ResetClickUI"
	screenGui.IgnoreGuiInset = true
	screenGui.ResetOnSpawn = false
	screenGui.Parent = playerGui

	frame = Instance.new("Frame")
	frame.Size = UDim2.new(0, 260, 0, 190)
	frame.Position = UDim2.new(0.5, -130, 0.5, -95)
	frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	frame.BackgroundTransparency = 1 -- для анимации
	frame.BorderSizePixel = 0
	frame.Active = true
	frame.Draggable = true
	frame.ClipsDescendants = true
	frame.Visible = true
	frame.Parent = screenGui

	local corner = Instance.new("UICorner"); corner.CornerRadius = UDim.new(0, 18); corner.Parent = frame

	shadow = Instance.new("ImageLabel")
	shadow.AnchorPoint = Vector2.new(0.5, 0.5)
	shadow.Position = UDim2.new(0.5, 0, 0.5, 6)
	shadow.Size = UDim2.new(1, 20, 1, 24)
	shadow.BackgroundTransparency = 1
	shadow.Image = "rbxassetid://1316045217"
	shadow.ImageTransparency = 1
	shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
	shadow.ZIndex = 0
	shadow.Parent = frame

	title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, 0, 0.18, 0)
	title.BackgroundTransparency = 1
	title.TextColor3 = Color3.fromRGB(255, 255, 255)
	title.Font = Enum.Font.GothamBold
	title.TextScaled = true
	title.Text = "Цикл: 0"
	title.Parent = frame

	statusLabel = Instance.new("TextLabel")
	statusLabel.Size = UDim2.new(1, 0, 0.12, 0)
	statusLabel.Position = UDim2.new(0, 0, 0.18, 0)
	statusLabel.BackgroundTransparency = 1
	statusLabel.TextColor3 = Color3.fromRGB(190, 190, 190)
	statusLabel.Font = Enum.Font.Gotham
	statusLabel.TextScaled = true
	statusLabel.Text = "Статус: OK"
	statusLabel.Parent = frame

	buttonHolder = Instance.new("Frame")
	buttonHolder.Size = UDim2.new(0.9, 0, 0.3, 0)
	buttonHolder.Position = UDim2.new(0.05, 0, 0.32, 0)
	buttonHolder.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
	buttonHolder.BorderSizePixel = 0
	buttonHolder.Parent = frame
	local holderCorner = Instance.new("UICorner"); holderCorner.CornerRadius = UDim.new(0, 12); holderCorner.Parent = buttonHolder

	local function createButton(text, color, pos)
		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(0.3, 0, 0.78, 0)
		btn.Position = pos
		btn.BackgroundColor3 = color
		btn.Text = text
		btn.TextScaled = true
		btn.Font = Enum.Font.GothamBold
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
		btn.AutoButtonColor = true
		btn.Parent = buttonHolder
		local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, 8); c.Parent = btn

		btn.MouseButton1Click:Connect(function()
			-- визуальный отклик
			pcall(function()
				local tweenDown = TweenService:Create(btn, TweenInfo.new(0.08), {BackgroundTransparency = 0.3})
				local tweenUp = TweenService:Create(btn, TweenInfo.new(0.12), {BackgroundTransparency = 0})
				tweenDown:Play(); tweenDown.Completed:Wait(); tweenUp:Play()
			end)
		end)
		return btn
	end

	startBtn = createButton("Старт", Color3.fromRGB(40, 200, 40), UDim2.new(0.02, 0, 0.06, 0))
	stopBtn  = createButton("Стоп", Color3.fromRGB(200, 50, 50), UDim2.new(0.35, 0, 0.06, 0))
	hideBtn  = createButton("Выключить", Color3.fromRGB(80, 80, 80), UDim2.new(0.68, 0, 0.06, 0))

	sliderLabel = Instance.new("TextLabel")
	sliderLabel.Size = UDim2.new(1, 0, 0.12, 0)
	sliderLabel.Position = UDim2.new(0, 0, 0.64, 0)
	sliderLabel.BackgroundTransparency = 1
	sliderLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
	sliderLabel.Font = Enum.Font.GothamSemibold
	sliderLabel.TextScaled = true
	sliderLabel.Text = "Интервал: " .. resetInterval .. " с"
	sliderLabel.Parent = frame

	sliderFrame = Instance.new("Frame")
	sliderFrame.Size = UDim2.new(0.9, 0, 0.08, 0)
	sliderFrame.Position = UDim2.new(0.05, 0, 0.78, 0)
	sliderFrame.BackgroundColor3 = Color3.fromRGB(55, 55, 55)
	sliderFrame.BorderSizePixel = 0
	sliderFrame.Parent = frame
	local sfCorner = Instance.new("UICorner"); sfCorner.CornerRadius = UDim.new(0,8); sfCorner.Parent = sliderFrame

	sliderButton = Instance.new("Frame")
	sliderButton.Size = UDim2.new(0.08, 0, 1, 0)
	sliderButton.BackgroundColor3 = Color3.fromRGB(0, 255, 180)
	sliderButton.BorderSizePixel = 0
	sliderButton.Parent = sliderFrame
	local sbCorner = Instance.new("UICorner"); sbCorner.CornerRadius = UDim.new(1,0); sbCorner.Parent = sliderButton

	-- анимация появления
	local fadeIn = TweenService:Create(frame, TweenInfo.new(0.32, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {BackgroundTransparency = 0.1})
	local shadowFade = TweenService:Create(shadow, TweenInfo.new(0.32), {ImageTransparency = 0.7})
	fadeIn:Play(); shadowFade:Play()
end)

-- ======= Слайдер логика (защищённо) ========
local dragging = false
safePcall(function()
	sliderButton.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true end
	end)
	sliderButton.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
	end)
end)

UIS.InputChanged:Connect(function(input)
	if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
		safePcall(function()
			local absPos = sliderFrame.AbsolutePosition.X
			local absSize = sliderFrame.AbsoluteSize.X
			if absSize <= 0 then return end
			local relative = math.clamp((input.Position.X - absPos) / absSize, 0, 1)
			local newVal = minVal + (maxVal - minVal) * relative
			resetInterval = math.round(newVal * 100) / 100
			sliderButton.Position = UDim2.new(math.clamp(relative - sliderButton.Size.X.Scale/2, 0, 1 - sliderButton.Size.X.Scale), 0, 0, 0)
			sliderLabel.Text = "Интервал: " .. resetInterval .. " с"
		end)
	end
end)

-- ====== Вспомогательные безопасные функции ======
local function safeClick(x, y)
	-- VIM не всегда доступен на всех клиентах/платформах -> pcall
	safePcall(function()
		if typeof(VIM) == "Instance" or typeof(VIM) == "table" then
			VIM:SendMouseButtonEvent(x, y, 0, true, game, 1)
			task.wait(0.03)
			VIM:SendMouseButtonEvent(x, y, 0, false, game, 1)
		end
	end)
end

local function clickAboveCenter()
	-- проверяем камера
	local ok, cam = pcall(function() return workspace.CurrentCamera end)
	if not ok or not cam then return end
	local vs = cam.ViewportSize
	local x = vs.X / 2
	local y = vs.Y / 2 + (vs.Y * clickOffsetY)
	safeClick(x, y)
end

local function safeKillCharacter()
	local ok, char = pcall(function() return player.Character end)
	if not ok or not char then return end
	local humanoid = char:FindFirstChildWhichIsA("Humanoid")
	if humanoid then
		pcall(function() humanoid.Health = 0 end)
	else
		local root = char:FindFirstChild("HumanoidRootPart")
		if root then
			pcall(function() root:Destroy() end)
		else
			pcall(function()
				for _, part in ipairs(char:GetChildren()) do
					if part:IsA("BasePart") then
						part:BreakJoints()
					end
				end
			end)
		end
	end
end

local function waitForRespawn(timeout)
	timeout = timeout or respawnTimeout
	local startTime = tick()

	-- если уже есть
	if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then return true end

	local fired = false
	local conn
	conn = player.CharacterAdded:Connect(function(ch)
		if ch and ch:FindFirstChild("HumanoidRootPart") then
			fired = true
			task.wait(0.05)
		end
	end)

	while tick() - startTime < timeout do
		if fired then
			if conn and conn.Connected then conn:Disconnect() end
			-- небольшая страховка
			local ch = player.Character
			local waited = 0
			while ch and not ch:FindFirstChild("HumanoidRootPart") and waited < 2 do
				task.wait(0.05); waited = waited + 0.05
			end
			return true
		end
		if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
			if conn and conn.Connected then conn:Disconnect() end
			return true
		end
		if not running then
			if conn and conn.Connected then conn:Disconnect() end
			return false
		end
		task.wait(0.08)
	end

	if conn and conn.Connected then conn:Disconnect() end
	-- пробуем форс-репоп
	pcall(function()
		if typeof(player.LoadCharacter) == "function" then
			pcall(function() player:LoadCharacter() end)
		end
	end)

	local extraStart = tick()
	while tick() - extraStart < 3 do
		if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then return true end
		task.wait(0.08)
	end
	return false
end

-- ====== Основной цикл ======
local lastCycleTick = tick()
local recoveryAttempts = 0

local function resetClickLoop()
	if not running then return end
	-- цикл
	while running do
		-- отметка прогресса
		lastCycleTick = tick()

		cycleCount = cycleCount + 1
		safePcall(function() if title then title.Text = "Цикл: " .. cycleCount end end)
		safePcall(function() if statusLabel then statusLabel.Text = "Статус: OK" end end)

		-- kill
		pcall(safeKillCharacter)

		-- click
		pcall(clickAboveCenter)

		-- wait respawn
		local ok = waitForRespawn(respawnTimeout)
		if not ok then
			safePcall(function() if statusLabel then statusLabel.Text = "Статус: ожидание/форс-репоп" end end)
			local waited = 0
			while running and waited < 1 do task.wait(0.1); waited = waited + 0.1 end
		end

		-- обновляем прогресс
		lastCycleTick = tick()

		-- wait interval
		local waited = 0
		while running and waited < resetInterval do
			task.wait(0.05)
			waited = waited + 0.05
		end
	end
end

-- ====== Watchdog: следит за застреванием и делает Stop->Start ======
local function attemptRecovery()
	safePcall(function() if statusLabel then statusLabel.Text = "Статус: Восстановление..." end end)
	-- Stop
	running = false
	safePcall(function() if startBtn then startBtn.BackgroundColor3 = Color3.fromRGB(40, 200, 40) end end)
	task.wait(0.18)
	-- Start
	if not running then
		running = true
		safePcall(function() if startBtn then startBtn.BackgroundColor3 = Color3.fromRGB(30, 255, 30) end end)
		task.spawn(function() pcall(resetClickLoop) end)
	end
end

task.spawn(function()
	while true do
		task.wait(watchdogCheckInterval)
		if not running then
			recoveryAttempts = 0
			continue
		end
		if tick() - lastCycleTick > watchdogTimeout then
			recoveryAttempts = recoveryAttempts + 1
			safePcall(function() if statusLabel then statusLabel.Text = "Статус: зависание → попытка " .. recoveryAttempts end end)
			pcall(attemptRecovery)
			if recoveryAttempts >= maxRecoveryAttempts then
				safePcall(function() if statusLabel then statusLabel.Text = "Статус: не восстановлено — остановлено" end end)
				running = false
				break
			end
			task.wait(math.max(1, watchdogCheckInterval))
			lastCycleTick = tick()
		else
			recoveryAttempts = 0
		end
	end
end)

-- ====== Кнопки управления (защищённо) ======
safePcall(function()
	if startBtn then
		startBtn.MouseButton1Click:Connect(function()
			if not running then
				running = true
				pcall(function() startBtn.BackgroundColor3 = Color3.fromRGB(30, 255, 30) end)
				task.spawn(function() pcall(resetClickLoop) end)
			end
		end)
	end
end)

safePcall(function()
	if stopBtn then
		stopBtn.MouseButton1Click:Connect(function()
			running = false
			pcall(function() startBtn.BackgroundColor3 = Color3.fromRGB(40, 200, 40) end)
			safePcall(function() if statusLabel then statusLabel.Text = "Статус: Остановлен" end end)
		end)
	end
end)

safePcall(function()
	if hideBtn and frame and shadow then
		hideBtn.MouseButton1Click:Connect(function()
			running = false
			local fadeOut = TweenService:Create(frame, TweenInfo.new(0.28, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {BackgroundTransparency = 1})
			local shadowFade = TweenService:Create(shadow, TweenInfo.new(0.28), {ImageTransparency = 1})
			fadeOut:Play(); shadowFade:Play()
			fadeOut.Completed:Connect(function() frame.Visible = false end)
		end)
	end
end)

-- ====== Автостарт (активируем после небольшой задержки, чтобы GUI успел создаться) ======
task.delay(0.5, function()
	-- задаём бегунок в правильную позицию
	safePcall(function()
		if sliderButton and sliderFrame then
			local relative = (resetInterval - minVal) / (maxVal - minVal)
			sliderButton.Position = UDim2.new(math.clamp(relative - sliderButton.Size.X.Scale/2, 0, 1 - sliderButton.Size.X.Scale), 0, 0, 0)
		end
	end)

	-- показываем GUI (на всякий случай)
	safePcall(function()
		if frame then
			frame.Visible = true
			-- плавный fade-in если BackgroundTransparency == 1
			if frame.BackgroundTransparency >= 1 and TweenService then
				local t = TweenService:Create(frame, TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {BackgroundTransparency = 0.1})
				local s = TweenService:Create(shadow, TweenInfo.new(0.35), {ImageTransparency = 0.7})
				t:Play(); s:Play()
			end
		end
	end)

	-- автозапуск
	running = true
	safePcall(function() if startBtn then startBtn.BackgroundColor3 = Color3.fromRGB(30, 255, 30) end end)
	task.spawn(function() pcall(resetClickLoop) end)
end)
