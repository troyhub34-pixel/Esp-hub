-- Criação da Interface
local ScreenGui = Instance.new("ScreenGui")
local Button = Instance.new("TextButton")

ScreenGui.Parent = game.CoreGui
ScreenGui.Name = "ESPButtonGui"

Button.Parent = ScreenGui
Button.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
Button.Position = UDim2.new(0, 100, 0, 100)
Button.Size = UDim2.new(0, 120, 0, 40)
Button.Text = "ESP OFF"
Button.TextColor3 = Color3.fromRGB(255, 255, 255)
Button.TextSize = 16
Button.Active = true
Button.Draggable = true  -- Botão agora é arrastável diretamente

-- Variáveis do ESP
local espEnabled = false
local highlights = {}

-- Criar contorno (Highlight)
local function createHighlight(player)
    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        local highlight = Instance.new("Highlight")
        highlight.Name = "ESP_Highlight"
        highlight.FillColor = Color3.fromRGB(255, 0, 0)
        highlight.OutlineColor = Color3.fromRGB(255, 0, 0)
        highlight.FillTransparency = 0.8
        highlight.OutlineTransparency = 0
        highlight.Adornee = player.Character
        highlight.Parent = game.CoreGui
        highlights[player] = highlight
    end
end

-- Remover contornos
local function removeHighlights()
    for player, highlight in pairs(highlights) do
        if highlight and highlight.Parent then
            highlight:Destroy()
        end
    end
    highlights = {}
end

-- Atualizar ESP para todos os jogadores
local function updateESP()
    for _, player in pairs(game.Players:GetPlayers()) do
        if player ~= game.Players.LocalPlayer and not highlights[player] then
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                createHighlight(player)
            end
            player.CharacterAdded:Connect(function()
                wait(1)
                if espEnabled then
                    createHighlight(player)
                end
            end)
        end
    end
end

-- Alternar ESP
local function toggleESP()
    espEnabled = not espEnabled
    if espEnabled then
        Button.Text = "ESP ON"
        updateESP()
        game.Players.PlayerAdded:Connect(function(player)
            player.CharacterAdded:Connect(function()
                wait(1)
                if espEnabled then
                    createHighlight(player)
                end
            end)
        end)
    else
        Button.Text = "ESP OFF"
        removeHighlights()
    end
end

-- Clique no botão
Button.MouseButton1Click:Connect(toggleESP)
