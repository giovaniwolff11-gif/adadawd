local Players = game:GetService("Players")
local ServerStorage = game:GetService("ServerStorage")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local TextChatService = game:GetService("TextChatService")

-- CONFIGURAÇÃO
local ADMINS = {
	[123456789] = true, -- troque pelo seu UserId
}

local TAGS = {
	DONO = Color3.fromRGB(255, 60, 60),
	ADMIN = Color3.fromRGB(60, 160, 255),
	VIP = Color3.fromRGB(255, 200, 0),
}

local MOEDAS = 999999

-- PASTAS (criadas sozinhas quando o jogo roda, se não existirem)
local function pegarPasta(pai, nome)
	local pasta = pai:FindFirstChild(nome)
	if not pasta then
		pasta = Instance.new("Folder")
		pasta.Name = nome
		pasta.Parent = pai
	end
	return pasta
end

local pastaSkins = pegarPasta(ReplicatedStorage, "Skins")
local pastaItens = pegarPasta(ServerStorage, "Itens")

-- JOGADORES
local function ehAdmin(player)
	return ADMINS[player.UserId] == true
		or RunService:IsStudio()
		or (game.CreatorType == Enum.CreatorType.User and player.UserId == game.CreatorId)
end

local function acharJogadores(admin, texto)
	texto = string.lower(texto or "eu")
	if texto == "eu" or texto == "" then
		return { admin }
	elseif texto == "todos" then
		return Players:GetPlayers()
	end
	for _, player in Players:GetPlayers() do
		if string.sub(string.lower(player.Name), 1, #texto) == texto then
			return { player }
		end
	end
	return {}
end

-- SKINS
local function darSkins(player)
	local inventario = pegarPasta(player, "SkinsDoJogador")
	for _, skin in pastaSkins:GetChildren() do
		if not inventario:FindFirstChild(skin.Name) then
			local valor = Instance.new("BoolValue")
			valor.Name = skin.Name
			valor.Value = true
			valor.Parent = inventario
		end
	end
end

-- ITENS
local function darItens(player)
	local mochila = player:FindFirstChildOfClass("Backpack")
	local starterGear = player:FindFirstChild("StarterGear")
	for _, item in pastaItens:GetChildren() do
		if item:IsA("Tool") then
			local naMao = player.Character and player.Character:FindFirstChild(item.Name)
			if mochila and not naMao and not mochila:FindFirstChild(item.Name) then
				item:Clone().Parent = mochila
			end
			-- mantém o item depois de morrer
			if starterGear and not starterGear:FindFirstChild(item.Name) then
				item:Clone().Parent = starterGear
			end
		end
	end
end

-- TUDO
local function darTudo(player)
	darSkins(player)
	darItens(player)
	local leaderstats = player:FindFirstChild("leaderstats")
	if leaderstats then
		for _, valor in leaderstats:GetChildren() do
			if valor:IsA("IntValue") or valor:IsA("NumberValue") then
				valor.Value = MOEDAS
			end
		end
	end
end

-- TAG
local function mostrarTag(player)
	local personagem = player.Character
	local cabeca = personagem and personagem:WaitForChild("Head", 10)
	if not cabeca then return end

	local antiga = cabeca:FindFirstChild("TagAdmin")
	if antiga then antiga:Destroy() end

	local nome = player:GetAttribute("Tag")
	if not nome then return end

	local gui = Instance.new("BillboardGui")
	gui.Name = "TagAdmin"
	gui.Size = UDim2.fromOffset(200, 40)
	gui.StudsOffset = Vector3.new(0, 3, 0)
	gui.AlwaysOnTop = true

	local texto = Instance.new("TextLabel")
	texto.Size = UDim2.fromScale(1, 1)
	texto.BackgroundTransparency = 1
	texto.Text = "[" .. nome .. "]"
	texto.TextColor3 = TAGS[nome]
	texto.TextStrokeTransparency = 0
	texto.TextScaled = true
	texto.Font = Enum.Font.GothamBold
	texto.Parent = gui
	gui.Parent = cabeca
end

local function darTag(player, nome)
	nome = string.upper(nome or "")
	if TAGS[nome] then
		player:SetAttribute("Tag", nome)
	elseif nome == "NENHUMA" then
		player:SetAttribute("Tag", nil)
	else
		warn("Essa tag não existe: " .. nome)
		return
	end
	mostrarTag(player)
end

-- COMANDOS
local function criarComando(nome, acao)
	local comando = Instance.new("TextChatCommand")
	comando.Name = "Admin_" .. nome
	comando.PrimaryAlias = "/" .. nome
	comando.Triggered:Connect(function(origem, mensagem)
		local admin = Players:GetPlayerByUserId(origem.UserId)
		if not admin or not ehAdmin(admin) then return end

		local partes = string.split(mensagem, " ")
		for _, alvo in acharJogadores(admin, partes[2]) do
			acao(alvo, partes[3])
		end
	end)
	comando.Parent = TextChatService
end

criarComando("skins", darSkins)
criarComando("tudo", darTudo)
criarComando("tag", darTag)

-- Recoloca a tag quando o jogador renasce
local function aoEntrar(player)
	player.CharacterAdded:Connect(function()
		mostrarTag(player)
	end)
	if player.Character then mostrarTag(player) end
end

Players.PlayerAdded:Connect(aoEntrar)
for _, player in Players:GetPlayers() do
	task.spawn(aoEntrar, player)
end
