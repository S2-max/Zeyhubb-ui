local ok, err = pcall(function()

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local LP = Players.LocalPlayer
if not LP then
    repeat task.wait() until Players.LocalPlayer
    LP = Players.LocalPlayer
end

local DISCORD_LINK = "https://discord.gg/g64WhEjdR2"
local DISCORD_SHORT = "discord.gg/g64WhEjdR2"
local ACCENT = Color3.fromRGB(80, 212, 122)
local BG     = Color3.fromRGB(14, 15, 18)
local DIM    = Color3.fromRGB(139, 144, 160)
local DISCORD_COLOR = Color3.fromRGB(88, 101, 242)

pcall(function()
    for _,g in ipairs(CoreGui:GetChildren()) do
        if g.Name == "ZeyHubbThanksCard" then g:Destroy() end
    end
end)
local pgui = LP:FindFirstChildOfClass("PlayerGui") or LP:WaitForChild("PlayerGui", 5)
if pgui then
    pcall(function()
        for _,g in ipairs(pgui:GetChildren()) do
            if g.Name == "ZeyHubbThanksCard" then g:Destroy() end
        end
    end)
end

local gui = Instance.new("ScreenGui")
gui.Name = "ZeyHubbThanksCard"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 9999
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local parented = false
pcall(function() if gethui then gui.Parent = gethui(); parented = true end end)
if not parented then pcall(function() gui.Parent = CoreGui; parented = true end) end
if not parented then pcall(function() gui.Parent = pgui; parented = true end) end
pcall(function() if syn and syn.protect_gui then syn.protect_gui(gui) end end)

local card = Instance.new("Frame", gui)
card.AnchorPoint = Vector2.new(0.5, 0)
card.Position = UDim2.new(0.5, 0, 0, 40)
card.Size = UDim2.fromOffset(420, 110)
card.BackgroundColor3 = BG
card.BorderSizePixel = 0
card.ZIndex = 10
Instance.new("UICorner", card).CornerRadius = UDim.new(0, 16)

local stroke = Instance.new("UIStroke", card)
stroke.Color = ACCENT
stroke.Thickness = 1.4
stroke.Transparency = 0.1

local glow = Instance.new("ImageLabel", card)
glow.BackgroundTransparency = 1
glow.AnchorPoint = Vector2.new(0.5, 0.5)
glow.Position = UDim2.new(0.5, 0, 0.5, 0)
glow.Size = UDim2.new(1, 50, 1, 50)
glow.Image = "rbxassetid://5028857084"
glow.ImageColor3 = ACCENT
glow.ImageTransparency = 0.5
glow.ScaleType = Enum.ScaleType.Slice
glow.SliceCenter = Rect.new(24,24,276,276)
glow.ZIndex = 9

local av = Instance.new("ImageLabel", card)
av.Position = UDim2.new(0, 22, 0.5, -32)
av.Size = UDim2.fromOffset(64, 64)
av.BackgroundColor3 = Color3.fromRGB(34, 34, 34)
av.BorderSizePixel = 0
av.Image = "rbxthumb://type=AvatarHeadShot&id=" .. LP.UserId .. "&w=150&h=150"
av.ZIndex = 11
Instance.new("UICorner", av).CornerRadius = UDim.new(1, 0)
local avStroke = Instance.new("UIStroke", av)
avStroke.Color = ACCENT
avStroke.Thickness = 2

local thanks = Instance.new("TextLabel", card)
thanks.BackgroundTransparency = 1
thanks.Position = UDim2.new(0, 100, 0, 16)
thanks.Size = UDim2.new(1, -110, 0, 22)
thanks.Text = "THANKS USING ZEYHUBB"
thanks.TextColor3 = ACCENT
thanks.Font = Enum.Font.GothamBlack
thanks.TextSize = 15
thanks.TextXAlignment = Enum.TextXAlignment.Left
thanks.TextStrokeColor3 = ACCENT
thanks.TextStrokeTransparency = 0.7
thanks.ZIndex = 11

local userLbl = Instance.new("TextLabel", card)
userLbl.BackgroundTransparency = 1
userLbl.Position = UDim2.new(0, 100, 0, 40)
userLbl.Size = UDim2.new(1, -110, 0, 16)
userLbl.Text = "@" .. LP.Name
userLbl.TextColor3 = DIM
userLbl.Font = Enum.Font.Gotham
userLbl.TextSize = 12
userLbl.TextXAlignment = Enum.TextXAlignment.Left
userLbl.ZIndex = 11

local dc = Instance.new("TextLabel", card)
dc.BackgroundColor3 = DISCORD_COLOR
dc.BorderSizePixel = 0
dc.Position = UDim2.new(0, 100, 0, 66)
dc.Size = UDim2.fromOffset(170, 28)
dc.Text = "  " .. DISCORD_SHORT
dc.TextColor3 = Color3.fromRGB(255,255,255)
dc.Font = Enum.Font.GothamBold
dc.TextSize = 11
dc.TextXAlignment = Enum.TextXAlignment.Left
dc.ZIndex = 11
Instance.new("UICorner", dc).CornerRadius = UDim.new(0, 6)

local copyBtn = Instance.new("TextButton", card)
copyBtn.BackgroundColor3 = Color3.fromRGB(42, 45, 53)
copyBtn.BorderSizePixel = 0
copyBtn.Position = UDim2.new(0, 276, 0, 66)
copyBtn.Size = UDim2.fromOffset(74, 28)
copyBtn.Text = "COPY"
copyBtn.TextColor3 = ACCENT
copyBtn.Font = Enum.Font.GothamBold
copyBtn.TextSize = 11
copyBtn.AutoButtonColor = false
copyBtn.ZIndex = 11
Instance.new("UICorner", copyBtn).CornerRadius = UDim.new(0, 6)
local copyStroke = Instance.new("UIStroke", copyBtn)
copyStroke.Color = Color3.fromRGB(58, 62, 72)
copyStroke.Thickness = 1

copyBtn.Activated:Connect(function()
    local clipOk = false
    pcall(function()
        if setclipboard then setclipboard(DISCORD_LINK); clipOk = true
        elseif toclipboard then toclipboard(DISCORD_LINK); clipOk = true
        elseif syn and syn.write_clipboard then syn.write_clipboard(DISCORD_LINK); clipOk = true
        end
    end)
    copyBtn.Text = clipOk and "COPIED" or "ERROR"
    copyBtn.BackgroundColor3 = clipOk and ACCENT or Color3.fromRGB(200,70,70)
    copyBtn.TextColor3 = Color3.fromRGB(13,14,17)
    task.delay(1.2, function()
        if copyBtn and copyBtn.Parent then
            copyBtn.Text = "COPY"
            copyBtn.BackgroundColor3 = Color3.fromRGB(42,45,53)
            copyBtn.TextColor3 = ACCENT
        end
    end)
end)

-- pulse 2s une seule fois
task.spawn(function()
    local steps = {
        {t = 0.25, thick = 2.6, glow = 0.15, s = 0.02},
        {t = 0.25, thick = 1.4, glow = 0.45, s = 0.1},
        {t = 0.25, thick = 2.6, glow = 0.2,  s = 0.02},
        {t = 0.25, thick = 1.4, glow = 0.5,  s = 0.1},
    }
    for _,v in ipairs(steps) do
        local info = TweenInfo.new(v.t, Enum.EasingStyle.Sine)
        TweenService:Create(stroke, info, {Thickness = v.thick, Transparency = v.s}):Play()
        TweenService:Create(glow, info, {ImageTransparency = v.glow}):Play()
        task.wait(v.t)
    end
end)

-- slide in
card.Position = UDim2.new(0.5, 0, 0, -140)
TweenService:Create(card, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
    Position = UDim2.new(0.5, 0, 0, 40)
}):Play()

-- auto destroy après 3s
task.delay(3, function()
    if gui and gui.Parent then
        local tw = TweenService:Create(card, TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            Position = UDim2.new(0.5, 0, 0, -140)
        })
        tw:Play()
        tw.Completed:Wait()
        gui:Destroy()
    end
end)

end)
if not ok then warn("[ZeyThanks] " .. tostring(err)) end
