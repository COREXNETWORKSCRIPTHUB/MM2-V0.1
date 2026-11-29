local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

local state = {
	espAll = false,
	espBox = false,
	espLine = false,
	espName = false,
	selectedKillTarget = nil,
	selectedKickTarget = nil,
	isFlinging = false,
	killActive = false,
	speedEnabled = false,
	speedValue = 16,
	flyEnabled = false,
	flySpeed = 20,
	spinEnabled = false,
	spinSpeed = 12,
	-- ทุกอย่างเกี่ยวกับปืนอยู่ใน state ของแท็บ GUN
	espGun = false,
	autoStoreGun = false,
	autoGrabGun = false
}

local espVisuals = {}
local flyBodyVel = nil
local flyBodyGyro = nil
local spinBodyAng = nil

local function getPlayerNames()
	local names = {}
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			table.insert(names, plr.Name)
		end
	end
	if #names == 0 then
		table.insert(names, "None")
	end
	return names
end

local function hasTool(player, toolName)
	local bp = player:FindFirstChild("Backpack")
	local char = player.Character
	return ((bp and bp:FindFirstChild(toolName)) or (char and char:FindFirstChild(toolName))) ~= nil
end

local function getRoleColor(player)
	if hasTool(player, "Knife") then
		return Color3.fromRGB(255, 55, 55)
	elseif hasTool(player, "Gun") then
		return Color3.fromRGB(55, 140, 255)
	end
	return Color3.fromRGB(70, 225, 115)
end

local function clearPlayerESP(plr)
	if plr.Character then
		local hl = plr.Character:FindFirstChild("CNHUBRUN_HL")
		if hl then hl:Destroy() end
		local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
		if hrp then
			for _, name in ipairs({ "CNHUBRUN_NameGui", "CNHUBRUN_BoxGui" }) do
				local g = hrp:FindFirstChild(name)
				if g then g:Destroy() end
			end
		end
	end
	local lineData = espVisuals[plr]
	if lineData and lineData.BeamPart then
		lineData.BeamPart:Destroy()
		espVisuals[plr] = nil
	end
end

local function clearGunESP()
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj.Name == "GunDrop" then
			for _, child in ipairs(obj:GetChildren()) do
				if child.Name == "CNHUBRUN_GunHL" or child.Name == "CNHUBRUN_GunGui" then
					child:Destroy()
				end
			end
		end
	end
end

local function clearAllESP()
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			clearPlayerESP(plr)
		end
	end
	clearGunESP()
end

local function updateGunESP()
	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj.Name == "GunDrop" and obj:IsA("BasePart") then
			if state.espGun then
				if not obj:FindFirstChild("CNHUBRUN_GunHL") then
					local hl = Instance.new("Highlight")
					hl.Name = "CNHUBRUN_GunHL"
					hl.FillColor = Color3.fromRGB(255, 215, 0)
					hl.OutlineColor = Color3.fromRGB(255, 255, 120)
					hl.FillTransparency = 0.35
					hl.Parent = obj
				end
				if not obj:FindFirstChild("CNHUBRUN_GunGui") then
					local bg = Instance.new("BillboardGui")
					bg.Name = "CNHUBRUN_GunGui"
					bg.Size = UDim2.new(0, 100, 0, 24)
					bg.StudsOffset = Vector3.new(0, 2, 0)
					bg.AlwaysOnTop = true
					bg.Parent = obj

					local lbl = Instance.new("TextLabel")
					lbl.Size = UDim2.new(1, 0, 1, 0)
					lbl.BackgroundTransparency = 1
					lbl.Text = "GUN DROP"
					lbl.TextColor3 = Color3.fromRGB(255, 225, 60)
					lbl.TextStrokeTransparency = 0.2
					lbl.TextSize = 12
					lbl.Font = Enum.Font.GothamBold
					lbl.Parent = bg
				end
			else
				for _, child in ipairs(obj:GetChildren()) do
					if child.Name == "CNHUBRUN_GunHL" or child.Name == "CNHUBRUN_GunGui" then
						child:Destroy()
					end
				end
			end
		end
	end
end

local function grabDroppedGun()
	local char = LocalPlayer.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	if not hrp then return end

	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj.Name == "GunDrop" and obj:IsA("BasePart") then
			local oldCF = hrp.CFrame
			hrp.CFrame = obj.CFrame
			task.wait(0.12)
			pcall(function()
				if firetouchinterest then
					firetouchinterest(hrp, obj, 0)
					task.wait(0.05)
					firetouchinterest(hrp, obj, 1)
				end
			end)
			if hrp and hrp.Parent then
				hrp.CFrame = oldCF
			end
			break
		end
	end
end

local function processAutoGrabGun()
	if not state.autoGrabGun then return end
	if hasTool(LocalPlayer, "Gun") then return end
	local char = LocalPlayer.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	if not hrp then return end

	for _, obj in ipairs(Workspace:GetDescendants()) do
		if obj.Name == "GunDrop" and obj:IsA("BasePart") then
			pcall(function()
				if firetouchinterest then
					firetouchinterest(hrp, obj, 0)
					task.wait(0.03)
					firetouchinterest(hrp, obj, 1)
				else
					hrp.CFrame = obj.CFrame
				end
			end)
			break
		end
	end
end

local function getKnife()
	local char = LocalPlayer.Character
	local bp = LocalPlayer:FindFirstChild("Backpack")
	if char and char:FindFirstChild("Knife") then
		return char:FindFirstChild("Knife")
	elseif bp and bp:FindFirstChild("Knife") then
		local knife = bp:FindFirstChild("Knife")
		local hum = char and char:FindFirstChildOfClass("Humanoid")
		if hum then
			hum:EquipTool(knife)
			task.wait(0.12)
		end
		return knife
	end
	return nil
end

local function attackTarget(targetPlr)
	if not targetPlr or targetPlr == LocalPlayer or not targetPlr.Character then
		return
	end
	local knife = getKnife()
	if not knife then
		return
	end

	local char = LocalPlayer.Character
	local myHRP = char and char:FindFirstChild("HumanoidRootPart")
	local targetHRP = targetPlr.Character:FindFirstChild("HumanoidRootPart")
	local targetHum = targetPlr.Character:FindFirstChildOfClass("Humanoid")

	if myHRP and targetHRP and targetHum and targetHum.Health > 0 then
		myHRP.CFrame = targetHRP.CFrame * CFrame.new(0, 0, 1.5)
		pcall(function()
			knife:Activate()
		end)
		task.wait(0.18)
	end
end

-- หมุนติดแนบตัวเป้าหมายความเร็วสูงเพื่อดีดออก
local function spinAndFlingTarget(targetPlr)
	if not targetPlr or targetPlr == LocalPlayer or not targetPlr.Character then
		return
	end
	local char = LocalPlayer.Character
	local myHRP = char and char:FindFirstChild("HumanoidRootPart")
	local myHum = char and char:FindFirstChildOfClass("Humanoid")
	local targetHRP = targetPlr.Character:FindFirstChild("HumanoidRootPart")
	local targetHum = targetPlr.Character:FindFirstChildOfClass("Humanoid")

	if not myHRP or not myHum or not targetHRP or not targetHum or targetHum.Health <= 0 then
		return
	end

	local oldCFrame = myHRP.CFrame
	local savedCanCollide = {}

	for _, part in ipairs(char:GetDescendants()) do
		if part:IsA("BasePart") then
			savedCanCollide[part] = part.CanCollide
			part.CanCollide = false
		end
	end

	local bav = Instance.new("BodyAngularVelocity")
	bav.Name = "CNHUBRUN_FastSpin"
	bav.AngularVelocity = Vector3.new(0, 32000, 0)
	bav.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
	bav.P = math.huge
	bav.Parent = myHRP

	local bv = Instance.new("BodyVelocity")
	bv.Name = "CNHUBRUN_FlingBurst"
	bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
	bv.P = math.huge
	bv.Parent = myHRP

	local spinAngle = 0
	local startClock = os.clock()
	while os.clock() - startClock < 1.15 and targetHRP.Parent and targetHum.Health > 0 and myHRP.Parent do
		spinAngle += 2.2
		local clingPos = targetHRP.Position + Vector3.new(0, 0.15, 0)
		myHRP.CFrame = CFrame.new(clingPos) * CFrame.Angles(0, spinAngle * 6, 0)
		myHRP.AssemblyAngularVelocity = Vector3.new(0, 32000, 0)
		myHRP.AssemblyLinearVelocity = Vector3.new(1500, 950, 1500)
		bv.Velocity = Vector3.new(1500, 950, 1500)

		RunService.Heartbeat:Wait()
	end

	if bav and bav.Parent then bav:Destroy() end
	if bv and bv.Parent then bv:Destroy() end

	for part, oldState in pairs(savedCanCollide) do
		if part and part.Parent then
			part.CanCollide = oldState
		end
	end

	if myHRP and myHRP.Parent then
		myHRP.AssemblyLinearVelocity = Vector3.zero
		myHRP.AssemblyAngularVelocity = Vector3.zero
		myHRP.CFrame = oldCFrame
	end
end

local function cleanupFly()
	if flyBodyVel and flyBodyVel.Parent then
		flyBodyVel:Destroy()
		flyBodyVel = nil
	end
	if flyBodyGyro and flyBodyGyro.Parent then
		flyBodyGyro:Destroy()
		flyBodyGyro = nil
	end
end

local function cleanupSpin()
	if spinBodyAng and spinBodyAng.Parent then
		spinBodyAng:Destroy()
		spinBodyAng = nil
	end
end

local function updateSpeedAndMovement()
	local char = LocalPlayer.Character
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	local hrp = char and char:FindFirstChild("HumanoidRootPart")

	if hum then
		if state.speedEnabled then
			hum.WalkSpeed = math.clamp(state.speedValue, 1, 50)
		elseif hum.WalkSpeed ~= 16 and not state.isFlinging then
			hum.WalkSpeed = 16
		end
	end

	if hrp and hum and not state.isFlinging then
		if state.flyEnabled then
			if not flyBodyVel or not flyBodyVel.Parent then
				flyBodyVel = Instance.new("BodyVelocity")
				flyBodyVel.Name = "CNHUBRUN_FlyVel"
				flyBodyVel.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
				flyBodyVel.P = math.huge
				flyBodyVel.Parent = hrp
			end
			if not flyBodyGyro or not flyBodyGyro.Parent then
				flyBodyGyro = Instance.new("BodyGyro")
				flyBodyGyro.Name = "CNHUBRUN_FlyGyro"
				flyBodyGyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
				flyBodyGyro.P = math.huge
				flyBodyGyro.Parent = hrp
			end

			local moveDir = hum.MoveDirection
			local camCF = Camera and Camera.CFrame or CFrame.identity
			local vel = Vector3.zero
			if moveDir.Magnitude > 0 then
				local forward = camCF.LookVector
				local right = camCF.RightVector
				local desired = (forward * moveDir.Z + right * moveDir.X)
				if desired.Magnitude > 0.05 then
					vel = desired.Unit * math.clamp(state.flySpeed, 1, 40) * 1.5
				end
			end
			if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
				vel = vel + Vector3.new(0, math.clamp(state.flySpeed, 1, 40) * 1.2, 0)
			elseif UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
				vel = vel - Vector3.new(0, math.clamp(state.flySpeed, 1, 40) * 1.2, 0)
			end

			flyBodyVel.Velocity = vel
			flyBodyGyro.CFrame = camCF
		else
			cleanupFly()
		end

		if state.spinEnabled then
			if not spinBodyAng or not spinBodyAng.Parent then
				spinBodyAng = Instance.new("BodyAngularVelocity")
				spinBodyAng.Name = "CNHUBRUN_SpinAng"
				spinBodyAng.MaxTorque = Vector3.new(0, math.huge, 0)
				spinBodyAng.P = math.huge
				spinBodyAng.Parent = hrp
			end
			local spd = math.clamp(state.spinSpeed, 1, 25) * 3.5
			spinBodyAng.AngularVelocity = Vector3.new(0, spd, 0)
		else
			cleanupSpin()
		end
	else
		cleanupFly()
		cleanupSpin()
	end
end

local function processAutoStoreGun()
	if not state.autoStoreGun then
		return
	end
	local char = LocalPlayer.Character
	local bp = LocalPlayer:FindFirstChild("Backpack")
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if not char or not bp or not hum then
		return
	end

	for _, tool in ipairs(char:GetChildren()) do
		if tool:IsA("Tool") then
			local lowerName = string.lower(tool.Name)
			if string.find(lowerName, "gun") or string.find(lowerName, "revolver") or string.find(lowerName, "pistol") or string.find(lowerName, "rifle") or string.find(lowerName, "shotgun") or string.find(lowerName, "smg") or tool:FindFirstChild("Ammo") or tool:FindFirstChild("FireRate") or tool:FindFirstChild("Muzzle") then
				pcall(function()
					tool.Parent = bp
				end)
			end
		end
	end
end

local function runKillAll()
	if state.killActive then return end
	state.killActive = true
	task.spawn(function()
		local knife = getKnife()
		if not knife then
			state.killActive = false
			return
		end
		local char = LocalPlayer.Character
		local myHRP = char and char:FindFirstChild("HumanoidRootPart")
		local oldCF = myHRP and myHRP.CFrame

		for _, plr in ipairs(Players:GetPlayers()) do
			if not state.killActive then break end
			if plr ~= LocalPlayer then
				attackTarget(plr)
			end
		end

		if myHRP and myHRP.Parent and oldCF then
			myHRP.CFrame = oldCF
		end
		state.killActive = false
	end)
end

local function runKillOneByOne()
	if state.killActive then return end
	state.killActive = true
	task.spawn(function()
		local knife = getKnife()
		if not knife then
			state.killActive = false
			return
		end
		local char = LocalPlayer.Character
		local myHRP = char and char:FindFirstChild("HumanoidRootPart")
		local oldCF = myHRP and myHRP.CFrame

		if state.selectedKillTarget and state.selectedKillTarget.Parent then
			attackTarget(state.selectedKillTarget)
		else
			for _, plr in ipairs(Players:GetPlayers()) do
				if not state.killActive then break end
				if plr ~= LocalPlayer then
					attackTarget(plr)
					break
				end
			end
		end

		if myHRP and myHRP.Parent and oldCF then
			myHRP.CFrame = oldCF
		end
		state.killActive = false
	end)
end

local function runKillOff()
	state.killActive = false
	local char = LocalPlayer.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	if hrp then
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
	end
end

local function runKickTarget(onStatus)
	if state.isFlinging then return end
	local target = state.selectedKickTarget
	if not target or not target.Parent then
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer then
				target = plr
				break
			end
		end
	end
	if not target then return end

	state.isFlinging = true
	if onStatus then onStatus("กำลังหมุนแนบตัวและดีด: " .. target.Name) end
	task.spawn(function()
		spinAndFlingTarget(target)
		if onStatus then onStatus("เป้าหมายที่เลือก: " .. target.Name .. " | ดีดเสร็จแล้ว") end
		state.isFlinging = false
	end)
end

local builtWithWindUI = false

pcall(function()
	local sources = {
		"https://github.com/Footagesus/WindUI/releases/latest/download/main.lua",
		"https://raw.githubusercontent.com/Footagesus/WindUI/main/dist/main.lua",
		"https://raw.githubusercontent.com/Footagesus/WindUI/main/main.lua"
	}

	local WindUI = nil
	for _, url in ipairs(sources) do
		local ok, res = pcall(function()
			return loadstring(game:HttpGet(url))()
		end)
		if ok and type(res) == "table" and type(res.CreateWindow) == "function" then
			WindUI = res
			break
		end
	end

	if not WindUI then return end

	local Window = WindUI:CreateWindow({
		Title = "CN-HUBRUN",
		Icon = "crosshair",
		Author = "CN-HUBRUN | Delta",
		Folder = "CN_HUBRUN_MM2",
		Size = UDim2.fromOffset(520, 360),
		Transparent = true,
		Theme = "Dark"
	})

	local EspTab = Window:Tab({ Title = "ESP", Icon = "eye" })
	local KillTab = Window:Tab({ Title = "kill", Icon = "swords" })
	local KickTab = Window:Tab({ Title = "kick", Icon = "wind" })
	local AllTab = Window:Tab({ Title = "ALL", Icon = "sliders" })
	local GunTab = Window:Tab({ Title = "GUN", Icon = "crosshair" })

	-- แท็บ ESP: เฉพาะผู้เล่น (ไม่ปนกับปืน)
	local EspSec = EspTab:Section({ Title = "Player ESP Controls", Opened = true })
	local tAll = EspSec:Toggle({
		Title = "ESP ALL",
		Desc = "Highlight ผู้เล่นทั้งหมด",
		Value = false,
		Callback = function(v) state.espAll = v end
	})
	EspSec:Button({
		Title = "ESP ALL OFF",
		Desc = "ปิด ESP ผู้เล่นทั้งหมด",
		Callback = function()
			state.espAll = false
			state.espBox = false
			state.espLine = false
			state.espName = false
			pcall(function()
				if tAll and tAll.Set then tAll:Set(false) end
				if tBox and tBox.Set then tBox:Set(false) end
				if tLine and tLine.Set then tLine:Set(false) end
				if tName and tName.Set then tName:Set(false) end
			end)
			for _, plr in ipairs(Players:GetPlayers()) do
				if plr ~= LocalPlayer then
					clearPlayerESP(plr)
				end
			end
		end
	})
	tBox = EspSec:Toggle({
		Title = "ESP BOX",
		Desc = "แสดงกรอบรอบตัวผู้เล่น",
		Value = false,
		Callback = function(v) state.espBox = v end
	})
	tLine = EspSec:Toggle({
		Title = "ESP LINE",
		Desc = "แสดงเส้นเชื่อมไปยังผู้เล่น",
		Value = false,
		Callback = function(v) state.espLine = v end
	})
	tName = EspSec:Toggle({
		Title = "ESP NAME",
		Desc = "แสดงชื่อและระยะห่าง",
		Value = false,
		Callback = function(v) state.espName = v end
	})

	local KillSec = KillTab:Section({ Title = "Kill Functions", Opened = true })
	local killNamePara = KillSec:Paragraph({
		Title = "NAME",
		Content = "เป้าหมายที่เลือก: ยังไม่ได้เลือก"
	})
	local killDrop = KillSec:Dropdown({
		Title = "เลือกเป้าหมาย",
		Values = getPlayerNames(),
		Value = getPlayerNames()[1],
		Callback = function(val)
			if val and val ~= "None" then
				state.selectedKillTarget = Players:FindFirstChild(val)
				pcall(function()
					killNamePara:Set({ Title = "NAME", Content = "เป้าหมายที่เลือก: " .. val })
				end)
			end
		end
	})
	KillSec:Button({ Title = "KILL ALL", Desc = "ฆ่าผู้เล่นทุกคน", Callback = runKillAll })
	KillSec:Button({ Title = "KALL ONE BY ONE", Desc = "ฆ่าเป้าหมายที่เลือกหรือทีละคน", Callback = runKillOneByOne })
	KillSec:Button({ Title = "KILL OFF", Desc = "หยุดการฆ่า", Callback = runKillOff })

	local KickSec = KickTab:Section({ Title = "Fling / Kick Functions", Opened = true })
	local kickNamePara = KickSec:Paragraph({
		Title = "MAME",
		Content = "เป้าหมายที่เลือก: ยังไม่ได้เลือก"
	})
	local kickDrop = KickSec:Dropdown({
		Title = "เลือกเป้าหมาย (MAME)",
		Values = getPlayerNames(),
		Value = getPlayerNames()[1],
		Callback = function(val)
			if val and val ~= "None" then
				state.selectedKickTarget = Players:FindFirstChild(val)
				pcall(function()
					kickNamePara:Set({ Title = "MAME", Content = "เป้าหมายที่เลือก: " .. val .. " | พร้อมหมุนแนบตัวและดีดออก" })
				end)
			end
		end
	})
	KickSec:Button({
		Title = "KICK",
		Desc = "หมุนแนบตัวและดีดเป้าหมายออก",
		Callback = function()
			runKickTarget(function(msg)
				pcall(function()
					kickNamePara:Set({ Title = "MAME", Content = msg })
				end)
			end)
		end
	})

	-- TAB 4: ALL (SPEED / FLY / SPIN)
	local AllSec = AllTab:Section({ Title = "Movement & Spin", Opened = true })
	local speedToggle = AllSec:Toggle({
		Title = "SPEED",
		Desc = "เปิด/ปิด ความเร็วการเดิน (ค่าเริ่มต้น: ปิด)",
		Value = false,
		Callback = function(v)
			state.speedEnabled = v
			if not v then
				local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
				if hum then hum.WalkSpeed = 16 end
			end
		end
	})
	AllSec:Button({
		Title = "SPEED off",
		Desc = "ปิดโหมดความเร็วและคืนค่าการเดินปกติ",
		Callback = function()
			state.speedEnabled = false
			pcall(function() if speedToggle and speedToggle.Set then speedToggle:Set(false) end end)
			local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
			if hum then hum.WalkSpeed = 16 end
		end
	})
	AllSec:Slider({
		Title = "SPEED (1-50)",
		Desc = "ปรับระดับความเร็ว 1 ถึง 50",
		Value = { Min = 1, Max = 50, Default = 16 },
		Callback = function(val)
			local num = type(val) == "table" and (val.Value or val.Default) or val
			state.speedValue = math.clamp(tonumber(num) or 16, 1, 50)
		end
	})

	local flyToggle = AllSec:Toggle({
		Title = "FLY",
		Desc = "เปิด/ปิด โหมดบิน (ค่าเริ่มต้น: ปิด)",
		Value = false,
		Callback = function(v)
			state.flyEnabled = v
			if not v then cleanupFly() end
		end
	})
	AllSec:Button({
		Title = "FLY off",
		Desc = "ปิดโหมดบินทันที",
		Callback = function()
			state.flyEnabled = false
			pcall(function() if flyToggle and flyToggle.Set then flyToggle:Set(false) end end)
			cleanupFly()
		end
	})
	AllSec:Slider({
		Title = "FLY (1-40)",
		Desc = "ปรับระดับความเร็วบิน 1 ถึง 40",
		Value = { Min = 1, Max = 40, Default = 20 },
		Callback = function(val)
			local num = type(val) == "table" and (val.Value or val.Default) or val
			state.flySpeed = math.clamp(tonumber(num) or 20, 1, 40)
		end
	})

	local spinToggle = AllSec:Toggle({
		Title = "SPIN",
		Desc = "เปิด/ปิด โหมดหมุนตัว (ค่าเริ่มต้น: ปิด)",
		Value = false,
		Callback = function(v)
			state.spinEnabled = v
			if not v then cleanupSpin() end
		end
	})
	AllSec:Button({
		Title = "SPIN off",
		Desc = "ปิดโหมดหมุนตัวทันที",
		Callback = function()
			state.spinEnabled = false
			pcall(function() if spinToggle and spinToggle.Set then spinToggle:Set(false) end end)
			cleanupSpin()
		end
	})
	AllSec:Slider({
		Title = "SPIN (1-25)",
		Desc = "ปรับระดับความเร็วหมุน 1 ถึง 25",
		Value = { Min = 1, Max = 25, Default = 12 },
		Callback = function(val)
			local num = type(val) == "table" and (val.Value or val.Default) or val
			state.spinSpeed = math.clamp(tonumber(num) or 12, 1, 25)
		end
	})

	-- TAB 5: GUN (รวมทุกอย่างเกี่ยวกับปืนไว้ในแท็บนี้เท่านั้น)
	local GunSec = GunTab:Section({ Title = "GUN Controls", Opened = true })
	local storeGunToggle = GunSec:Toggle({
		Title = "Store automatic firearms",
		Desc = "เก็บอาวุธปืนอัตโนมัติเข้ากระเป๋า (ค่าเริ่มต้น: ปิด)",
		Value = false,
		Callback = function(v)
			state.autoStoreGun = v
		end
	})
	GunSec:Button({
		Title = "Store automatic firearms off",
		Desc = "ปิดการเก็บอาวุธปืนอัตโนมัติ",
		Callback = function()
			state.autoStoreGun = false
			pcall(function() if storeGunToggle and storeGunToggle.Set then storeGunToggle:Set(false) end end)
		end
	})
	local gunEspToggle = GunSec:Toggle({
		Title = "GUN ESP",
		Desc = "แสดงตำแหน่งปืนที่ตก (GunDrop)",
		Value = false,
		Callback = function(v)
			state.espGun = v
			if not v then clearGunESP() end
		end
	})
	GunSec:Button({
		Title = "GUN ESP off",
		Desc = "ปิดการแสดงตำแหน่งปืนที่ตก",
		Callback = function()
			state.espGun = false
			pcall(function() if gunEspToggle and gunEspToggle.Set then gunEspToggle:Set(false) end end)
			clearGunESP()
		end
	})
	local autoGrabToggle = GunSec:Toggle({
		Title = "Auto Grab Gun",
		Desc = "เก็บปืนที่ตกอัตโนมัติ (ค่าเริ่มต้น: ปิด)",
		Value = false,
		Callback = function(v)
			state.autoGrabGun = v
		end
	})
	GunSec:Button({
		Title = "Auto Grab Gun off",
		Desc = "ปิดการเก็บปืนที่ตกอัตโนมัติ",
		Callback = function()
			state.autoGrabGun = false
			pcall(function() if autoGrabToggle and autoGrabToggle.Set then autoGrabToggle:Set(false) end end)
		end
	})
	GunSec:Button({
		Title = "Grab Gun Drop",
		Desc = "ไปเก็บปืนที่ตกทันทีแล้วกลับจุดเดิม",
		Callback = grabDroppedGun
	})

	Players.PlayerAdded:Connect(function()
		task.wait(0.25)
		local list = getPlayerNames()
		pcall(function() if killDrop and killDrop.Refresh then killDrop:Refresh(list, true) end end)
		pcall(function() if kickDrop and kickDrop.Refresh then kickDrop:Refresh(list, true) end end)
	end)

	Players.PlayerRemoving:Connect(function(plr)
		task.wait(0.15)
		local list = getPlayerNames()
		pcall(function() if killDrop and killDrop.Refresh then killDrop:Refresh(list, true) end end)
		pcall(function() if kickDrop and kickDrop.Refresh then kickDrop:Refresh(list, true) end end)
	end)

	builtWithWindUI = true
end)

if not builtWithWindUI then
	local guiParent = pcall(function() return gethui() end) and gethui() or LocalPlayer:WaitForChild("PlayerGui")
	if guiParent:FindFirstChild("CN_HUBRUN_Fallback") then
		guiParent.CN_HUBRUN_Fallback:Destroy()
	end

	local sg = Instance.new("ScreenGui")
	sg.Name = "CN_HUBRUN_Fallback"
	sg.ResetOnSpawn = false
	sg.Parent = guiParent

	local main = Instance.new("Frame")
	main.Size = UDim2.fromOffset(450, 300)
	main.Position = UDim2.new(0.5, -225, 0.5, -150)
	main.BackgroundColor3 = Color3.fromRGB(20, 22, 27)
	main.BorderSizePixel = 0
	main.Active = true
	main.Draggable = true
	main.Parent = sg
	Instance.new("UICorner", main).CornerRadius = UDim.new(0, 8)

	local top = Instance.new("TextLabel")
	top.Size = UDim2.new(1, 0, 0, 32)
	top.BackgroundColor3 = Color3.fromRGB(30, 33, 40)
	top.Text = "  CN-HUBRUN (Fallback UI)"
	top.TextColor3 = Color3.fromRGB(255, 255, 255)
	top.TextXAlignment = Enum.TextXAlignment.Left
	top.Font = Enum.Font.GothamBold
	top.TextSize = 14
	top.Parent = main
	Instance.new("UICorner", top).CornerRadius = UDim.new(0, 8)

	local tabBar = Instance.new("ScrollingFrame")
	tabBar.Size = UDim2.new(0, 105, 1, -40)
	tabBar.Position = UDim2.new(0, 6, 0, 36)
	tabBar.BackgroundTransparency = 1
	tabBar.ScrollBarThickness = 2
	tabBar.CanvasSize = UDim2.new(0, 0, 0, 220)
	tabBar.Parent = main

	local content = Instance.new("Frame")
	content.Size = UDim2.new(1, -122, 1, -40)
	content.Position = UDim2.new(0, 116, 0, 36)
	content.BackgroundColor3 = Color3.fromRGB(26, 29, 36)
	content.BorderSizePixel = 0
	content.Parent = main
	Instance.new("UICorner", content).CornerRadius = UDim.new(0, 8)

	local pages = {}
	local function makePage()
		local f = Instance.new("ScrollingFrame")
		f.Size = UDim2.new(1, -12, 1, -12)
		f.Position = UDim2.new(0, 6, 0, 6)
		f.BackgroundTransparency = 1
		f.ScrollBarThickness = 4
		f.CanvasSize = UDim2.new(0, 0, 0, 520)
		f.Visible = false
		f.Parent = content
		local layout = Instance.new("UIListLayout", f)
		layout.Padding = UDim.new(0, 6)
		table.insert(pages, f)
		return f
	end

	local espPage = makePage()
	espPage.Visible = true
	local killPage = makePage()
	local kickPage = makePage()
	local allPage = makePage()
	local gunPage = makePage()

	local function makeTabBtn(txt, y, page)
		local b = Instance.new("TextButton")
		b.Size = UDim2.new(1, 0, 0, 30)
		b.Position = UDim2.new(0, 0, 0, y)
		b.BackgroundColor3 = Color3.fromRGB(38, 42, 52)
		b.Text = txt
		b.TextColor3 = Color3.fromRGB(255, 255, 255)
		b.Font = Enum.Font.GothamSemibold
		b.TextSize = 12
		b.Parent = tabBar
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
		b.MouseButton1Click:Connect(function()
			for _, p in ipairs(pages) do
				p.Visible = (p == page)
			end
		end)
	end

	makeTabBtn("ESP", 0, espPage)
	makeTabBtn("kill", 35, killPage)
	makeTabBtn("kick", 70, kickPage)
	makeTabBtn("ALL", 105, allPage)
	makeTabBtn("GUN", 140, gunPage)

	local function addBtn(parent, txt, cb)
		local b = Instance.new("TextButton")
		b.Size = UDim2.new(1, -6, 0, 30)
		b.BackgroundColor3 = Color3.fromRGB(48, 54, 68)
		b.Text = txt
		b.TextColor3 = Color3.fromRGB(255, 255, 255)
		b.Font = Enum.Font.GothamSemibold
		b.TextSize = 12
		b.Parent = parent
		Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
		b.MouseButton1Click:Connect(cb)
		return b
	end

	local function addAdjustRow(parent, labelPrefix, minVal, maxVal, stepVal, getVal, setVal)
		local row = Instance.new("Frame")
		row.Size = UDim2.new(1, -6, 0, 32)
		row.BackgroundColor3 = Color3.fromRGB(34, 38, 46)
		row.Parent = parent
		Instance.new("UICorner", row).CornerRadius = UDim.new(0, 6)

		local minusBtn = Instance.new("TextButton")
		minusBtn.Size = UDim2.new(0, 34, 1, -6)
		minusBtn.Position = UDim2.new(0, 3, 0, 3)
		minusBtn.BackgroundColor3 = Color3.fromRGB(55, 62, 78)
		minusBtn.Text = "-"
		minusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
		minusBtn.Font = Enum.Font.GothamBold
		minusBtn.TextSize = 14
		minusBtn.Parent = row
		Instance.new("UICorner", minusBtn).CornerRadius = UDim.new(0, 5)

		local valLbl = Instance.new("TextLabel")
		valLbl.Size = UDim2.new(1, -76, 1, 0)
		valLbl.Position = UDim2.new(0, 38, 0, 0)
		valLbl.BackgroundTransparency = 1
		valLbl.Text = labelPrefix .. ": " .. tostring(getVal())
		valLbl.TextColor3 = Color3.fromRGB(240, 245, 250)
		valLbl.Font = Enum.Font.GothamSemibold
		valLbl.TextSize = 12
		valLbl.Parent = row

		local plusBtn = Instance.new("TextButton")
		plusBtn.Size = UDim2.new(0, 34, 1, -6)
		plusBtn.Position = UDim2.new(1, -37, 0, 3)
		plusBtn.BackgroundColor3 = Color3.fromRGB(55, 62, 78)
		plusBtn.Text = "+"
		plusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
		plusBtn.Font = Enum.Font.GothamBold
		plusBtn.TextSize = 14
		plusBtn.Parent = row
		Instance.new("UICorner", plusBtn).CornerRadius = UDim.new(0, 5)

		local function refreshText()
			valLbl.Text = labelPrefix .. " (" .. minVal .. "-" .. maxVal .. "): " .. tostring(getVal())
		end
		refreshText()

		minusBtn.MouseButton1Click:Connect(function()
			setVal(math.clamp(getVal() - stepVal, minVal, maxVal))
			refreshText()
		end)
		plusBtn.MouseButton1Click:Connect(function()
			setVal(math.clamp(getVal() + stepVal, minVal, maxVal))
			refreshText()
		end)
	end

	local bAll = addBtn(espPage, "ESP ALL: OFF", function() end)
	local bBox = addBtn(espPage, "ESP BOX: OFF", function() end)
	local bLine = addBtn(espPage, "ESP LINE: OFF", function() end)
	local bName = addBtn(espPage, "ESP NAME: OFF", function() end)

	local function refreshEspLabels()
		bAll.Text = "ESP ALL: " .. (state.espAll and "ON" or "OFF")
		bBox.Text = "ESP BOX: " .. (state.espBox and "ON" or "OFF")
		bLine.Text = "ESP LINE: " .. (state.espLine and "ON" or "OFF")
		bName.Text = "ESP NAME: " .. (state.espName and "ON" or "OFF")
	end

	bAll.MouseButton1Click:Connect(function() state.espAll = not state.espAll; refreshEspLabels() end)
	bBox.MouseButton1Click:Connect(function() state.espBox = not state.espBox; refreshEspLabels() end)
	bLine.MouseButton1Click:Connect(function() state.espLine = not state.espLine; refreshEspLabels() end)
	bName.MouseButton1Click:Connect(function() state.espName = not state.espName; refreshEspLabels() end)

	addBtn(espPage, "ESP ALL OFF", function()
		state.espAll = false; state.espBox = false; state.espLine = false; state.espName = false
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer then
				clearPlayerESP(plr)
			end
		end
		refreshEspLabels()
	end)

	local kNameLbl = Instance.new("TextLabel")
	kNameLbl.Size = UDim2.new(1, -6, 0, 28)
	kNameLbl.BackgroundColor3 = Color3.fromRGB(34, 38, 46)
	kNameLbl.Text = "NAME: ยังไม่ได้เลือก"
	kNameLbl.TextColor3 = Color3.fromRGB(230, 235, 240)
	kNameLbl.Font = Enum.Font.Gotham
	kNameLbl.TextSize = 12
	kNameLbl.Parent = killPage
	Instance.new("UICorner", kNameLbl).CornerRadius = UDim.new(0, 6)

	local killListFrame = Instance.new("Frame")
	killListFrame.Size = UDim2.new(1, -6, 0, 72)
	killListFrame.BackgroundColor3 = Color3.fromRGB(30, 33, 40)
	killListFrame.Parent = killPage
	Instance.new("UICorner", killListFrame).CornerRadius = UDim.new(0, 6)
	local klLayout = Instance.new("UIListLayout", killListFrame)
	klLayout.Padding = UDim.new(0, 2)

	local kickNameLbl = Instance.new("TextLabel")
	kickNameLbl.Size = UDim2.new(1, -6, 0, 28)
	kickNameLbl.BackgroundColor3 = Color3.fromRGB(34, 38, 46)
	kickNameLbl.Text = "MAME: ยังไม่ได้เลือก"
	kickNameLbl.TextColor3 = Color3.fromRGB(230, 235, 240)
	kickNameLbl.Font = Enum.Font.Gotham
	kickNameLbl.TextSize = 12
	kickNameLbl.Parent = kickPage
	Instance.new("UICorner", kickNameLbl).CornerRadius = UDim.new(0, 6)

	local kickListFrame = Instance.new("Frame")
	kickListFrame.Size = UDim2.new(1, -6, 0, 72)
	kickListFrame.BackgroundColor3 = Color3.fromRGB(30, 33, 40)
	kickListFrame.Parent = kickPage
	Instance.new("UICorner", kickListFrame).CornerRadius = UDim.new(0, 6)
	local kckLayout = Instance.new("UIListLayout", kickListFrame)
	kckLayout.Padding = UDim.new(0, 2)

	local function rebuildPlayerPickers()
		for _, c in ipairs(killListFrame:GetChildren()) do
			if c:IsA("TextButton") then c:Destroy() end
		end
		for _, c in ipairs(kickListFrame:GetChildren()) do
			if c:IsA("TextButton") then c:Destroy() end
		end
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer then
				local kb = Instance.new("TextButton")
				kb.Size = UDim2.new(1, 0, 0, 22)
				kb.BackgroundColor3 = Color3.fromRGB(45, 50, 60)
				kb.Text = plr.Name
				kb.TextColor3 = Color3.fromRGB(255, 255, 255)
				kb.TextSize = 11
				kb.Font = Enum.Font.Gotham
				kb.Parent = killListFrame
				kb.MouseButton1Click:Connect(function()
					state.selectedKillTarget = plr
					kNameLbl.Text = "NAME: " .. plr.Name
				end)

				local fb = Instance.new("TextButton")
				fb.Size = UDim2.new(1, 0, 0, 22)
				fb.BackgroundColor3 = Color3.fromRGB(45, 50, 60)
				fb.Text = plr.Name
				fb.TextColor3 = Color3.fromRGB(255, 255, 255)
				fb.TextSize = 11
				fb.Font = Enum.Font.Gotham
				fb.Parent = kickListFrame
				fb.MouseButton1Click:Connect(function()
					state.selectedKickTarget = plr
					kickNameLbl.Text = "MAME: " .. plr.Name .. " | พร้อมหมุนแนบตัวและดีดออก"
				end)
			end
		end
	end

	rebuildPlayerPickers()
	Players.PlayerAdded:Connect(rebuildPlayerPickers)
	Players.PlayerRemoving:Connect(rebuildPlayerPickers)

	addBtn(killPage, "KILL ALL", runKillAll)
	addBtn(killPage, "KALL ONE BY ONE", runKillOneByOne)
	addBtn(killPage, "KILL OFF", runKillOff)

	addBtn(kickPage, "KICK", function()
		runKickTarget(function(msg)
			kickNameLbl.Text = "MAME: " .. msg
		end)
	end)

	-- ALL Page controls
	local bSpeed = addBtn(allPage, "SPEED: OFF", function() end)
	bSpeed.MouseButton1Click:Connect(function()
		state.speedEnabled = not state.speedEnabled
		bSpeed.Text = "SPEED: " .. (state.speedEnabled and "ON" or "OFF")
	end)
	addBtn(allPage, "SPEED off", function()
		state.speedEnabled = false
		bSpeed.Text = "SPEED: OFF"
		local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
		if hum then hum.WalkSpeed = 16 end
	end)
	addAdjustRow(allPage, "SPEED", 1, 50, 2, function() return state.speedValue end, function(v) state.speedValue = v end)

	local bFly = addBtn(allPage, "FLY: OFF", function() end)
	bFly.MouseButton1Click:Connect(function()
		state.flyEnabled = not state.flyEnabled
		bFly.Text = "FLY: " .. (state.flyEnabled and "ON" or "OFF")
		if not state.flyEnabled then cleanupFly() end
	end)
	addBtn(allPage, "FLY off", function()
		state.flyEnabled = false
		bFly.Text = "FLY: OFF"
		cleanupFly()
	end)
	addAdjustRow(allPage, "FLY", 1, 40, 2, function() return state.flySpeed end, function(v) state.flySpeed = v end)

	local bSpin = addBtn(allPage, "SPIN: OFF", function() end)
	bSpin.MouseButton1Click:Connect(function()
		state.spinEnabled = not state.spinEnabled
		bSpin.Text = "SPIN: " .. (state.spinEnabled and "ON" or "OFF")
		if not state.spinEnabled then cleanupSpin() end
	end)
	addBtn(allPage, "SPIN off", function()
		state.spinEnabled = false
		bSpin.Text = "SPIN: OFF"
		cleanupSpin()
	end)
	addAdjustRow(allPage, "SPIN", 1, 25, 1, function() return state.spinSpeed end, function(v) state.spinSpeed = v end)

	-- GUN Page controls (รวมทุกอย่างเกี่ยวกับปืนไว้ที่นี่)
	local bStoreGun = addBtn(gunPage, "Store automatic firearms: OFF", function() end)
	bStoreGun.MouseButton1Click:Connect(function()
		state.autoStoreGun = not state.autoStoreGun
		bStoreGun.Text = "Store automatic firearms: " .. (state.autoStoreGun and "ON" or "OFF")
	end)
	addBtn(gunPage, "Store automatic firearms off", function()
		state.autoStoreGun = false
		bStoreGun.Text = "Store automatic firearms: OFF"
	end)

	local bGunEsp = addBtn(gunPage, "GUN ESP: OFF", function() end)
	bGunEsp.MouseButton1Click:Connect(function()
		state.espGun = not state.espGun
		if not state.espGun then clearGunESP() end
		bGunEsp.Text = "GUN ESP: " .. (state.espGun and "ON" or "OFF")
	end)
	addBtn(gunPage, "GUN ESP off", function()
		state.espGun = false
		clearGunESP()
		bGunEsp.Text = "GUN ESP: OFF"
	end)

	local bAutoGrab = addBtn(gunPage, "Auto Grab Gun: OFF", function() end)
	bAutoGrab.MouseButton1Click:Connect(function()
		state.autoGrabGun = not state.autoGrabGun
		bAutoGrab.Text = "Auto Grab Gun: " .. (state.autoGrabGun and "ON" or "OFF")
	end)
	addBtn(gunPage, "Auto Grab Gun off", function()
		state.autoGrabGun = false
		bAutoGrab.Text = "Auto Grab Gun: OFF"
	end)

	addBtn(gunPage, "Grab Gun Drop", grabDroppedGun)
end

RunService.RenderStepped:Connect(function()
	Camera = Workspace.CurrentCamera
	pcall(updateGunESP)
	pcall(processAutoGrabGun)
	pcall(updateSpeedAndMovement)
	pcall(processAutoStoreGun)

	local myChar = LocalPlayer.Character
	local myHRP = myChar and myChar:FindFirstChild("HumanoidRootPart")

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local char = plr.Character
			local hrp = char and char:FindFirstChild("HumanoidRootPart")
			local hum = char and char:FindFirstChildOfClass("Humanoid")
			local color = getRoleColor(plr)

			if char and hrp and hum and hum.Health > 0 then
				local hl = char:FindFirstChild("CNHUBRUN_HL")
				if state.espAll then
					if not hl then
						hl = Instance.new("Highlight")
						hl.Name = "CNHUBRUN_HL"
						hl.FillTransparency = 0.45
						hl.OutlineTransparency = 0
						hl.Parent = char
					end
					hl.FillColor = color
					hl.OutlineColor = color
				elseif hl then
					hl:Destroy()
				end

				local boxGui = hrp:FindFirstChild("CNHUBRUN_BoxGui")
				if state.espBox then
					if not boxGui then
						boxGui = Instance.new("BillboardGui")
						boxGui.Name = "CNHUBRUN_BoxGui"
						boxGui.Size = UDim2.new(4, 0, 5.5, 0)
						boxGui.AlwaysOnTop = true
						boxGui.Parent = hrp

						local frame = Instance.new("Frame")
						frame.Name = "BoxFrame"
						frame.Size = UDim2.new(1, 0, 1, 0)
						frame.BackgroundTransparency = 1
						frame.Parent = boxGui

						local stroke = Instance.new("UIStroke")
						stroke.Name = "BoxStroke"
						stroke.Thickness = 2
						stroke.Parent = frame
					end
					local stroke = boxGui:FindFirstChild("BoxFrame") and boxGui.BoxFrame:FindFirstChild("BoxStroke")
					if stroke then
						stroke.Color = color
					end
				elseif boxGui then
					boxGui:Destroy()
				end

				local nameGui = hrp:FindFirstChild("CNHUBRUN_NameGui")
				if state.espName then
					if not nameGui then
						nameGui = Instance.new("BillboardGui")
						nameGui.Name = "CNHUBRUN_NameGui"
						nameGui.Size = UDim2.new(0, 160, 0, 28)
						nameGui.StudsOffset = Vector3.new(0, 3.5, 0)
						nameGui.AlwaysOnTop = true
						nameGui.Parent = hrp

						local lbl = Instance.new("TextLabel")
						lbl.Name = "NameLbl"
						lbl.Size = UDim2.new(1, 0, 1, 0)
						lbl.BackgroundTransparency = 1
						lbl.TextStrokeTransparency = 0.2
						lbl.TextSize = 13
						lbl.Font = Enum.Font.GothamBold
						lbl.Parent = nameGui
					end
					local lbl = nameGui:FindFirstChild("NameLbl")
					if lbl then
						local dist = myHRP and math.floor((myHRP.Position - hrp.Position).Magnitude) or 0
						lbl.Text = string.format("%s [%dm]", plr.Name, dist)
						lbl.TextColor3 = color
					end
				elseif nameGui then
					nameGui:Destroy()
				end

				if state.espLine and myHRP then
					local lineData = espVisuals[plr]
					if not lineData or not lineData.BeamPart or not lineData.BeamPart.Parent then
						local part = Instance.new("Part")
						part.Name = "CNHUBRUN_LinePart"
						part.Anchored = true
						part.CanCollide = false
						part.Material = Enum.Material.Neon
						part.Transparency = 0.25
						part.Parent = Workspace
						lineData = { BeamPart = part }
						espVisuals[plr] = lineData
					end
					local p1 = myHRP.Position
					local p2 = hrp.Position
					local dist = (p2 - p1).Magnitude
					lineData.BeamPart.Size = Vector3.new(0.08, 0.08, math.max(0.1, dist))
					lineData.BeamPart.CFrame = CFrame.lookAt(p1, p2) * CFrame.new(0, 0, -dist / 2)
					lineData.BeamPart.Color = color
				elseif espVisuals[plr] and espVisuals[plr].BeamPart then
					espVisuals[plr].BeamPart:Destroy()
					espVisuals[plr] = nil
				end
			else
				clearPlayerESP(plr)
			end
		end
	end
end)

Players.PlayerRemoving:Connect(function(plr)
	clearPlayerESP(plr)
	if state.selectedKillTarget == plr then
		state.selectedKillTarget = nil
	end
	if state.selectedKickTarget == plr then
		state.selectedKickTarget = nil
	end
end)
