local UserInputService = game:GetService("UserInputService")
local player = game.Players.LocalPlayer
local character = script.Parent
local humanoid = character:FindFirstChildOfClass("Humanoid")
local canDash = true

local animation = Instance.new("Animation")
animation.AnimationId = "rbxassetid://86330126461496"

local particleTemplate = script:FindFirstChildOfClass("ParticleEmitter")

local dashSound = workspace:FindFirstChild("Dash:)")

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.Q and canDash and humanoid then
		canDash = false

		local humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
		if humanoidRootPart then
			local dashSpeed = 200
			local dashDuration = 0.2
			local dashDirection = humanoidRootPart.CFrame.LookVector
			local originalVelocity = humanoidRootPart.AssemblyLinearVelocity

			humanoidRootPart.AssemblyLinearVelocity = dashDirection * dashSpeed

			task.spawn(function()

				local tracks = humanoid:GetPlayingAnimationTracks()
				for i, track in tracks do
					track:Stop(0)
				end

				local dashTrack = humanoid:LoadAnimation(animation)
				dashTrack.Priority = Enum.AnimationPriority.Action
				dashTrack:Play()
			end)

			if particleTemplate then
				task.spawn(function()
					local particle = particleTemplate:Clone()
					particle.Parent = humanoidRootPart
					particle.Enabled = true
					task.wait(dashDuration)
					particle.Enabled = false
					particle:Destroy()
				end)
			end

			if dashSound then
				task.spawn(function()
					dashSound:Stop()
					dashSound:Play()
				end)
			end

			task.wait(dashDuration)
			humanoidRootPart.AssemblyLinearVelocity = Vector3.new(0, originalVelocity.Y, 0)
		end

		task.wait(1)
		canDash = true
	end
end)

