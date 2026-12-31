# Portfolio
### Balloon Player Pop
When the player jumps, using TweenService, I was able to expend only the player's body parts when in R6 (does not work in R15). It will later "pop" them like a balloon, hence the name.

## Script Info
```lua
-- local script in StarterCharacterScripts (does use a remote in replicatedStorage)
local character = script.Parent
local humanoid = character:WaitForChild("Humanoid")

local humanoid2 = Instance.new("Humanoid")

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Event = ReplicatedStorage:WaitForChild("Events"):WaitForChild("Jumped")

humanoid.Jumping:Connect(function(active) -- yes, I know there's a better way of doing this but I only spent like 3 minutes max of my time trying to finish)
	print(active)
	if humanoid.JumpHeight ~= 0 and not active then
		Event:FireServer(character)
	end	
end)
```
```lua
-- server script in ServerScriptService (does use a remote in replicatedstorage)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Event = ReplicatedStorage:WaitForChild("Events"):WaitForChild("Jumped")
local TweenService = game:GetService("TweenService")

local function JumpedFunction(player: Player, character: Model)
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	print(humanoid)
	if not humanoid then return end
	
	humanoid.JumpHeight = 0
	humanoid.WalkSpeed = 0
	
	for _, part in pairs(character:GetChildren()) do
		if part:IsA("Part") then
			print(true, part)
			TweenService:Create(part, TweenInfo.new(3, Enum.EasingStyle.Cubic, Enum.EasingDirection.InOut), {Size = Vector3.new(10, 5, 10)}):Play()
		end
	end
	task.wait(3)
	humanoid:TakeDamage(humanoid.Health)
	Instance.new("Explosion").Parent = character
	
	for _, part in pairs(character:GetChildren()) do
		if part:IsA("Part") or part:IsA("Accessory") then
			part:Destroy()
		end
	end
end

Event.OnServerEvent:Connect(JumpedFunction)
```

### Output:
When the player jumps, no matter what device, it will fire a remote event to the server with the character and player. The local function will find the <b>R6 body parts</b> and expend them using TweenService. After the tween is finished, the player will disppear by destroying all visible parts and setting their health to 0.
