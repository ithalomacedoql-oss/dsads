-- ESP COMPLETO - FUNCIONAL
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local lp = Players.LocalPlayer

-- Variáveis de controle
local boxEnabled = false
local lineEnabled = false

-- Criar GUI principal
local function CriarESP()
    -- Remover GUI antiga se existir
    local oldGui = game:GetService("CoreGui"):FindFirstChild("ESP_Completo")
    if oldGui then oldGui:Destroy() end
    
    local gui = Instance.new("ScreenGui")
    gui.Name = "ESP_Completo"
    gui.Parent = game:GetService("CoreGui")
    
    -- Painel principal
    local panel = Instance.new("Frame")
    panel.Size = UDim2.new(0, 280, 0, 150)
    panel.Position = UDim2.new(0, 10, 1, -160)
    panel.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
    panel.BackgroundTransparency = 0.15
    panel.BorderSizePixel = 0
    panel.Parent = gui
    
    -- Cantos arredondados
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = panel
    
    -- Título
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, 0, 0, 35)
    title.Position = UDim2.new(0, 0, 0, 5)
    title.BackgroundTransparency = 1
    title.Text = "🎯 ESP SYSTEM"
    title.TextColor3 = Color3.fromRGB(255, 255, 255)
    title.TextSize = 18
    title.Font = Enum.Font.GothamBold
    title.Parent = panel
    
    -- Botão ESP BOX
    local boxBtn = Instance.new("TextButton")
    boxBtn.Size = UDim2.new(0, 250, 0, 40)
    boxBtn.Position = UDim2.new(0.5, -125, 0, 45)
    boxBtn.Text = "📦 ESP BOX [DESLIGADO]"
    boxBtn.BackgroundColor3 = Color3.fromRGB(100, 100, 255)
    boxBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    boxBtn.TextSize = 16
    boxBtn.Font = Enum.Font.GothamBold
    boxBtn.Parent = panel
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 8)
    btnCorner.Parent = boxBtn
    
    -- Botão ESP LINE
    local lineBtn = Instance.new("TextButton")
    lineBtn.Size = UDim2.new(0, 250, 0, 40)
    lineBtn.Position = UDim2.new(0.5, -125, 0, 95)
    lineBtn.Text = "📏 ESP LINE [DESLIGADO]"
    lineBtn.BackgroundColor3 = Color3.fromRGB(100, 200, 100)
    lineBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    lineBtn.TextSize = 16
    lineBtn.Font = Enum.Font.GothamBold
    lineBtn.Parent = panel
    
    local lineCorner = Instance.new("UICorner")
    lineCorner.CornerRadius = UDim.new(0, 8)
    lineCorner.Parent = lineBtn
    
    -- Texto de informação
    local infoText = Instance.new("TextLabel")
    infoText.Size = UDim2.new(1, -20, 0, 30)
    infoText.Position = UDim2.new(0, 10, 1, -35)
    infoText.BackgroundTransparency = 1
    infoText.Text = "👥 Aguardando jogadores..."
    infoText.TextColor3 = Color3.fromRGB(200, 200, 200)
    infoText.TextSize = 12
    infoText.Font = Enum.Font.Gotham
    infoText.TextXAlignment = Enum.TextXAlignment.Left
    infoText.Parent = panel
    
    -- Armazenar objetos ESP
    local boxes = {}
    local lines = {}
    
    -- Criar bounding box
    local function CreateBox(player)
        if not player.Character then return nil end
        local rootPart = player.Character:FindFirstChild("HumanoidRootPart")
        if not rootPart then return nil end
        
        local box = Instance.new("BoxHandleAdornment")
        box.Name = "ESP_Box"
        box.Adornee = rootPart
        box.Size = Vector3.new(3.5, 5, 2.5)
        box.Color3 = Color3.fromRGB(0, 255, 0)
        box.Transparency = 0.4
        box.AlwaysOnTop = true
        box.ZIndex = 10
        box.Parent = player.Character
        return box
    end
    
    -- Criar linha
    local function CreateLine(player)
        if not player.Character then return nil end
        local rootPart = player.Character:FindFirstChild("HumanoidRootPart")
        if not rootPart then return nil end
        
        local line = Instance.new("SelectionBox")
        line.Name = "ESP_Line"
        line.Adornee = rootPart
        line.Color3 = Color3.fromRGB(0, 255, 255)
        line.LineThickness = 2
        line.Transparency = 0.3
        line.Parent = player.Character
        return line
    end
    
    -- Remover ESPs de um player
    local function RemoveESP(player)
        if boxes[player] then
            pcall(function() boxes[player]:Destroy() end)
            boxes[player] = nil
        end
        if lines[player] then
            pcall(function() lines[player]:Destroy() end)
            lines[player] = nil
        end
    end
    
    -- Atualizar todos os ESPs
    local function UpdateAllESP()
        local players = Players:GetPlayers()
        local playerCount = 0
        
        for _, player in ipairs(players) do
            if player ~= lp and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                playerCount = playerCount + 1
                
                -- Gerenciar boxes
                if boxEnabled then
                    if not boxes[player] then
                        local newBox = CreateBox(player)
                        if newBox then boxes[player] = newBox end
                    end
                else
                    if boxes[player] then
                        pcall(function() boxes[player]:Destroy() end)
                        boxes[player] = nil
                    end
                end
                
                -- Gerenciar linhas
                if lineEnabled then
                    if not lines[player] then
                        local newLine = CreateLine(player)
                        if newLine then lines[player] = newLine end
                    end
                else
                    if lines[player] then
                        pcall(function() lines[player]:Destroy() end)
                        lines[player] = nil
                    end
                end
            else
                RemoveESP(player)
            end
        end
        
        -- Atualizar texto informativo
        local boxStatus = boxEnabled and "✅" or "❌"
        local lineStatus = lineEnabled and "✅" or "❌"
        infoText.Text = string.format("👥 Jogadores: %d   |   📦 Box: %s   |   📏 Line: %s", playerCount, boxStatus, lineStatus)
    end
    
    -- Ações dos botões
    boxBtn.MouseButton1Click:Connect(function()
        boxEnabled = not boxEnabled
        boxBtn.Text = boxEnabled and "📦 ESP BOX [LIGADO] ✅" or "📦 ESP BOX [DESLIGADO] ❌"
        boxBtn.BackgroundColor3 = boxEnabled and Color3.fromRGB(0, 200, 0) or Color3.fromRGB(100, 100, 255)
        
        if not boxEnabled then
            for _, box in pairs(boxes) do
                pcall(function() box:Destroy() end)
            end
            boxes = {}
        end
        UpdateAllESP()
    end)
    
    lineBtn.MouseButton1Click:Connect(function()
        lineEnabled = not lineEnabled
        lineBtn.Text = lineEnabled and "📏 ESP LINE [LIGADO] ✅" or "📏 ESP LINE [DESLIGADO] ❌"
        lineBtn.BackgroundColor3 = lineEnabled and Color3.fromRGB(0, 200, 0) or Color3.fromRGB(100, 200, 100)
        
        if not lineEnabled then
            for _, line in pairs(lines) do
                pcall(function() line:Destroy() end)
            end
            lines = {}
        end
        UpdateAllESP()
    end)
    
    -- Loop de atualização
    RunService.RenderStepped:Connect(function()
        pcall(UpdateAllESP)
    end)
    
    -- Monitorar novos jogadores
    Players.PlayerAdded:Connect(function(player)
        player.CharacterAdded:Connect(function()
            wait(0.5)
            pcall(UpdateAllESP)
        end)
    end)
    
    -- Monitorar saída de jogadores
    Players.PlayerRemoving:Connect(function(player)
        RemoveESP(player)
    end)
    
    print("✅ ESP System carregado! Procure o painel no canto inferior ESQUERDO da tela!")
end

-- Executar
pcall(CriarESP)
