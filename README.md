 
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- =========================================================
-- CONFIGURACIÓN
-- =========================================================

local animales = {
	A = "🐜", B = "🐻", C = "🐱", D = "🐶", E = "🦅",
	F = "🦩", G = "🦒", H = "🦛", I = "🦎", J = "🐗",
	K = "🐨", L = "🦁", M = "🐒", N = "🦦", O = "🐻‍❄️",
	P = "🐼", Q = "🦚", R = "🦏", S = "🐍", T = "🐯",
	U = "🦄", V = "🦌", W = "🐺", X = "🦎", Y = "🦙",
	Z = "🦓"
}

local texto = ""
local posicion = 0
local mostrarAnimales = true
local tamañoActual = 50

-- =========================================================
-- GUI PRINCIPAL
-- =========================================================

local gui = Instance.new("ScreenGui")
gui.Name = "TecladoAnimal"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.Parent = playerGui

local app = Instance.new("Frame")
app.Name = "App"
app.Size = UDim2.fromOffset(600, 500)
app.Position = UDim2.new(0.5, -300, 0.5, -250)
app.BackgroundTransparency = 1
app.Parent = gui

-- =========================================================
-- PANTALLA DE TEXTO
-- =========================================================

local pantalla = Instance.new("TextBox")
pantalla.Name = "Texto"
pantalla.Size = UDim2.new(1, 0, 0, 80)
pantalla.Position = UDim2.new(0, 0, 0, 0)
pantalla.BackgroundColor3 = Color3.fromRGB(34, 34, 34)
pantalla.BorderSizePixel = 0
pantalla.TextColor3 = Color3.new(1, 1, 1)
pantalla.TextSize = 18
pantalla.TextXAlignment = Enum.TextXAlignment.Left
pantalla.TextYAlignment = Enum.TextYAlignment.Top
pantalla.TextWrapped = true
pantalla.MultiLine = true
pantalla.ClearTextOnFocus = false
pantalla.PlaceholderText = "Escribe aquí..."
pantalla.Text = ""
pantalla.Parent = app

local esquina = Instance.new("UICorner")
esquina.CornerRadius = UDim.new(0, 10)
esquina.Parent = pantalla

local borde = Instance.new("UIStroke")
borde.Color = Color3.fromRGB(85, 85, 85)
borde.Thickness = 2
borde.Parent = pantalla

-- =========================================================
-- TECLADO
-- =========================================================

local teclado = Instance.new("Frame")
teclado.Name = "Teclado"
teclado.Size = UDim2.new(1, 0, 0, 300)
teclado.Position = UDim2.new(0, 0, 0, 90)
teclado.BackgroundTransparency = 1
teclado.Parent = app

local grid = Instance.new("UIGridLayout")
grid.CellSize = UDim2.new(0, 95, 0, 48)
grid.CellPadding = UDim2.new(0, 4, 0, 4)
grid.Parent = teclado

-- =========================================================
-- ACTUALIZAR TEXTO
-- =========================================================

local function actualizarPantalla()
	pantalla.Text = texto
end

-- =========================================================
-- ESCRIBIR
-- =========================================================

local function escribir(valor)
	local antes = string.sub(texto, 1, posicion)
	local despues = string.sub(texto, posicion + 1)

	texto = antes .. valor .. despues
	posicion += #valor

	actualizarPantalla()
end

-- =========================================================
-- BORRAR
-- =========================================================

local function borrar()
	if posicion <= 0 then
		return
	end

	texto =
		string.sub(texto, 1, posicion - 1)
		.. string.sub(texto, posicion + 1)

	posicion -= 1

	actualizarPantalla()
end

-- =========================================================
-- CREAR TECLA
-- =========================================================

local function crearTecla(letra)
	local boton = Instance.new("TextButton")

	boton.Name = "Tecla_" .. letra
	boton.BackgroundColor3 = Color3.fromRGB(51, 51, 51)
	boton.TextColor3 = Color3.new(1, 1, 1)
	boton.TextSize = 16
	boton.Text = letra .. "\n" .. (animales[letra] or "")
	boton.AutoButtonColor = true
	boton.Parent = teclado

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 7)
	corner.Parent = boton

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(85, 85, 85)
	stroke.Parent = boton

	boton.MouseButton1Click:Connect(function()
		escribir(letra)
	end)

	return boton
end

-- =========================================================
-- LETRAS
-- =========================================================

for i = 65, 90 do
	local letra = string.char(i)
	crearTecla(letra)
end

-- =========================================================
-- BOTONES ESPECIALES
-- =========================================================

local function crearEspecial(nombre, funcion)
	local boton = Instance.new("TextButton")

	boton.Name = nombre
	boton.Size = UDim2.new(0, 190, 0, 48)
	boton.BackgroundColor3 = Color3.fromRGB(51, 51, 51)
	boton.TextColor3 = Color3.new(1, 1, 1)
	boton.TextSize = 14
	boton.Text = nombre
	boton.Parent = teclado

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 7)
	corner.Parent = boton

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(85, 85, 85)
	stroke.Parent = boton

	boton.MouseButton1Click:Connect(funcion)

	return boton
end

crearEspecial("␣ ESPACIO", function()
	escribir(" ")
end)

crearEspecial("⌫ BORRAR", function()
	borrar()
end)

crearEspecial("↵ ENTER", function()
	escribir("\n")
end)

crearEspecial("📋 COPIAR", function()
	if texto == "" then
		return
	end

	print("Texto preparado para copiar:")
	print(texto)
end)

-- =========================================================
-- VENTANA DE PEGAR
-- =========================================================

local function abrirPegar()
	local vieja = gui:FindFirstChild("VentanaPegar")

	if vieja then
		vieja:Destroy()
	end

	local ventana = Instance.new("Frame")
	ventana.Name = "VentanaPegar"
	ventana.Size = UDim2.fromOffset(500, 220)
	ventana.Position = UDim2.new(0.5, -250, 0.5, -110)
	ventana.BackgroundColor3 = Color3.fromRGB(34, 34, 34)
	ventana.ZIndex = 300
	ventana.Parent = gui

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 12)
	corner.Parent = ventana

	local titulo = Instance.new("TextLabel")
	titulo.Size = UDim2.new(1, -20, 0, 35)
	titulo.Position = UDim2.new(0, 10, 0, 10)
	titulo.BackgroundTransparency = 1
	titulo.TextColor3 = Color3.new(1, 1, 1)
	titulo.TextSize = 18
	titulo.Text = "📥 Pegar texto"
	titulo.ZIndex = 301
	titulo.Parent = ventana

	local entrada = Instance.new("TextBox")
	entrada.Size = UDim2.new(1, -20, 0, 90)
	entrada.Position = UDim2.new(0, 10, 0, 50)
	entrada.BackgroundColor3 = Color3.fromRGB(51, 51, 51)
	entrada.TextColor3 = Color3.new(1, 1, 1)
	entrada.TextSize = 16
	entrada.TextWrapped = true
	entrada.MultiLine = true
	entrada.ClearTextOnFocus = false
	entrada.PlaceholderText = "Pega o escribe aquí..."
	entrada.Text = ""
	entrada.ZIndex = 301
	entrada.Parent = ventana

	local aceptar = Instance.new("TextButton")
	aceptar.Size = UDim2.fromOffset(120, 40)
	aceptar.Position = UDim2.new(0, 10, 1, -50)
	aceptar.BackgroundColor3 = Color3.fromRGB(68, 68, 68)
	aceptar.TextColor3 = Color3.new(1, 1, 1)
	aceptar.Text = "PEGAR"
	aceptar.ZIndex = 301
	aceptar.Parent = ventana

	aceptar.MouseButton1Click:Connect(function()
		escribir(entrada.Text)
		ventana:Destroy()
	end)

	local cancelar = Instance.new("TextButton")
	cancelar.Size = UDim2.fromOffset(120, 40)
	cancelar.Position = UDim2.new(0, 140, 1, -50)
	cancelar.BackgroundColor3 = Color3.fromRGB(68, 68, 68)
	cancelar.TextColor3 = Color3.new(1, 1, 1)
	cancelar.Text = "CANCELAR"
	cancelar.ZIndex = 301
	cancelar.Parent = ventana

	cancelar.MouseButton1Click:Connect(function()
		ventana:Destroy()
	end)

	entrada:CaptureFocus()
end

crearEspecial("📥 PEGAR", abrirPegar)

-- =========================================================
-- TOUCHPAD
-- =========================================================

local touchpad = Instance.new("Frame")
touchpad.Name = "Touchpad"
touchpad.Size = UDim2.new(1, 0, 0, 90)
touchpad.Position = UDim2.new(0, 0, 1, -90)
touchpad.BackgroundColor3 = Color3.fromRGB(28, 28, 28)
touchpad.Parent = app

local touchCorner = Instance.new("UICorner")
touchCorner.CornerRadius = UDim.new(0, 12)
touchCorner.Parent = touchpad

local touchTexto = Instance.new("TextLabel")
touchTexto.Size = UDim2.new(1, 0, 1, 0)
touchTexto.BackgroundTransparency = 1
touchTexto.TextColor3 = Color3.fromRGB(100, 100, 100)
touchTexto.TextSize = 18
touchTexto.Text = "🖱️ TOUCHPAD"
touchTexto.Parent = touchpad

-- =========================================================
-- CURSOR
-- =========================================================

local cursor = Instance.new("TextLabel")
cursor.Name = "Cursor"
cursor.Size = UDim2.fromOffset(40, 40)
cursor.BackgroundTransparency = 1
cursor.Text = "⬆️"
cursor.TextSize = 28
cursor.ZIndex = 100
cursor.Parent = gui

local camera = workspace.CurrentCamera
local viewport = camera.ViewportSize

local mouseX = viewport.X / 2
local mouseY = viewport.Y / 2

local function moverCursor(x, y)
	local actualViewport = workspace.CurrentCamera.ViewportSize

	mouseX = math.clamp(x, 0, actualViewport.X - 1)
	mouseY = math.clamp(y, 0, actualViewport.Y - 1)

	cursor.Position = UDim2.fromOffset(mouseX, mouseY)
end

-- =========================================================
-- MOVIMIENTO TOUCHPAD
-- =========================================================

local tocando = false
local anteriorX = 0
local anteriorY = 0

touchpad.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		tocando = true
		anteriorX = input.Position.X
		anteriorY = input.Position.Y
	end
end)

touchpad.InputChanged:Connect(function(input)
	if not tocando then
		return
	end

	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseMovement then

		local dx = input.Position.X - anteriorX
		local dy = input.Position.Y - anteriorY

		moverCursor(
			mouseX + dx * 1.4,
			mouseY + dy * 1.4
		)

		anteriorX = input.Position.X
		anteriorY = input.Position.Y
	end
end)

touchpad.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		tocando = false
	end
end)

-- =========================================================
-- AJUSTES
-- =========================================================

local ajustes = Instance.new("TextButton")
ajustes.Name = "Ajustes"
ajustes.Size = UDim2.fromOffset(45, 45)
ajustes.Position = UDim2.new(1, -55, 0, 10)
ajustes.BackgroundColor3 = Color3.fromRGB(51, 51, 51)
ajustes.Text = "⚙️"
ajustes.TextSize = 22
ajustes.TextColor3 = Color3.new(1, 1, 1)
ajustes.ZIndex = 150
ajustes.Parent = gui

local ajustesCorner = Instance.new("UICorner")
ajustesCorner.CornerRadius = UDim.new(1, 0)
ajustesCorner.Parent = ajustes

-- =========================================================
-- PANEL DE AJUSTES
-- =========================================================

local panel = Instance.new("Frame")
panel.Name = "Panel"
panel.Size = UDim2.fromOffset(270, 480)
panel.Position = UDim2.new(1, -280, 0, 60)
panel.BackgroundColor3 = Color3.fromRGB(34, 34, 34)
panel.Visible = false
panel.ZIndex = 200
panel.Parent = gui

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 10)
panelCorner.Parent = panel

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 6)
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Parent = panel

-- =========================================================
-- FUNCIÓN DE AJUSTES
-- =========================================================

local function crearAjuste(nombre, funcion)
	local boton = Instance.new("TextButton")
	boton.Size = UDim2.new(1, -20, 0, 38)
	boton.BackgroundColor3 = Color3.fromRGB(68, 68, 68)
	boton.TextColor3 = Color3.new(1, 1, 1)
	boton.TextSize = 14
	boton.Text = nombre
	boton.ZIndex = 201
	boton.Parent = panel

	boton.MouseButton1Click:Connect(funcion)

	return boton
end

-- =========================================================
-- ANIMALES
-- =========================================================

crearAjuste("🐾 Mostrar animales", function()
	mostrarAnimales = true

	for _, objeto in ipairs(teclado:GetChildren()) do
		if objeto:IsA("TextButton") then
			local nombre = objeto.Name

			if string.sub(nombre, 1, 6) == "Tecla_" then
				local letra = string.sub(nombre, 7)

				objeto.Text =
					letra .. "\n" .. (animales[letra] or "")
			end
		end
	end
end)

crearAjuste("🔤 Ocultar animales", function()
	mostrarAnimales = false

	for _, objeto in ipairs(teclado:GetChildren()) do
		if objeto:IsA("TextButton") then
			local nombre = objeto.Name

			if string.sub(nombre, 1, 6) == "Tecla_" then
				local letra = string.sub(nombre, 7)
				objeto.Text = letra
			end
		end
	end
end)

-- =========================================================
-- TAMAÑO 1 - 100
-- =========================================================

local tamañoContenedor = Instance.new("Frame")
tamañoContenedor.Name = "ControlTamaño"
tamañoContenedor.Size = UDim2.new(1, -20, 0, 70)
tamañoContenedor.BackgroundTransparency = 1
tamañoContenedor.LayoutOrder = 3
tamañoContenedor.Parent = panel

local tamañoLabel = Instance.new("TextLabel")
tamañoLabel.Size = UDim2.new(1, 0, 0, 28)
tamañoLabel.BackgroundTransparency = 1
tamañoLabel.TextColor3 = Color3.new(1, 1, 1)
tamañoLabel.TextSize = 14
tamañoLabel.Text = "Tamaño: 50"
tamañoLabel.ZIndex = 202
tamañoLabel.Parent = tamañoContenedor

local barraFondo = Instance.new("Frame")
barraFondo.Size = UDim2.new(1, -20, 0, 12)
barraFondo.Position = UDim2.new(0, 10, 0, 40)
barraFondo.BackgroundColor3 = Color3.fromRGB(75, 75, 75)
barraFondo.ZIndex = 202
barraFondo.Parent = tamañoContenedor

local barraCorner = Instance.new("UICorner")
barraCorner.CornerRadius = UDim.new(1, 0)
barraCorner.Parent = barraFondo

local barra = Instance.new("Frame")
barra.Size = UDim2.new(0.5, 0, 1, 0)
barra.BackgroundColor3 = Color3.fromRGB(130, 130, 130)
barra.ZIndex = 203
barra.Parent = barraFondo

local barraCorner2 = Instance.new("UICorner")
barraCorner2.CornerRadius = UDim.new(1, 0)
barraCorner2.Parent = barra

local deslizador = Instance.new("TextButton")
deslizador.Size = UDim2.fromOffset(26, 26)
deslizador.Position = UDim2.new(0.5, -13, 0.5, -13)
deslizador.BackgroundColor3 = Color3.new(1, 1, 1)
deslizador.Text = ""
deslizador.AutoButtonColor = false
deslizador.ZIndex = 204
deslizador.Parent = barraFondo

local deslizadorCorner = Instance.new("UICorner")
deslizadorCorner.CornerRadius = UDim.new(1, 0)
deslizadorCorner.Parent = deslizador

local function aplicarTamaño(valor)
	tamañoActual = math.clamp(math.floor(valor), 1, 100)

	local porcentaje = (tamañoActual - 1) / 99

	barra.Size = UDim2.new(porcentaje, 0, 1, 0)

	deslizador.Position = UDim2.new(
		porcentaje,
		-13,
		0.5,
		-13
	)

	tamañoLabel.Text = "Tamaño: " .. tamañoActual

	local ancho = 300 + (tamañoActual / 100) * 300
	local alto = 300 + (tamañoActual / 100) * 200

	app.Size = UDim2.fromOffset(
		math.floor(ancho),
		math.floor(alto)
	)

	-- Mantiene la ventana dentro de la pantalla
	local viewportActual = workspace.CurrentCamera.ViewportSize

	local x = math.clamp(
		app.AbsolutePosition.X,
		0,
		math.max(0, viewportActual.X - app.AbsoluteSize.X)
	)

	local y = math.clamp(
		app.AbsolutePosition.Y,
		0,
		math.max(0, viewportActual.Y - app.AbsoluteSize.Y)
	)

	app.Position = UDim2.fromOffset(x, y)
end

local function cambiarTamañoDesdeX(x)
	local inicio = barraFondo.AbsolutePosition.X
	local ancho = barraFondo.AbsoluteSize.X

	if ancho <= 0 then
		return
	end

	local porcentaje = math.clamp(
		(x - inicio) / ancho,
		0,
		1
	)

	local valor = 1 + porcentaje * 99

	aplicarTamaño(valor)
end

local moviendoTamaño = false

deslizador.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		moviendoTamaño = true
	end
end)

barraFondo.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		cambiarTamañoDesdeX(input.Position.X)
		moviendoTamaño = true
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if moviendoTamaño then
		if input.UserInputType == Enum.UserInputType.Touch
			or input.UserInputType == Enum.UserInputType.MouseMovement then

			cambiarTamañoDesdeX(input.Position.X)
		end
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		moviendoTamaño = false
	end
end)

-- =========================================================
-- FONDOS
-- =========================================================

crearAjuste("Fondo negro", function()
	app.BackgroundTransparency = 0
	app.BackgroundColor3 = Color3.fromRGB(17, 17, 17)
end)

crearAjuste("Fondo azul", function()
	app.BackgroundTransparency = 0
	app.BackgroundColor3 = Color3.fromRGB(16, 32, 64)
end)

crearAjuste("Fondo verde", function()
	app.BackgroundTransparency = 0
	app.BackgroundColor3 = Color3.fromRGB(18, 53, 31)
end)

crearAjuste("Fondo morado", function()
	app.BackgroundTransparency = 0
	app.BackgroundColor3 = Color3.fromRGB(50, 21, 72)
end)

crearAjuste("Fondo rosa", function()
	app.BackgroundTransparency = 0
	app.BackgroundColor3 = Color3.fromRGB(69, 27, 50)
end)

-- =========================================================
-- CURSORES
-- =========================================================

crearAjuste("⬆️ Cursor", function()
	cursor.Text = "⬆️"
end)

crearAjuste("🐱 Cursor", function()
	cursor.Text = "🐱"
end)

crearAjuste("🐶 Cursor", function()
	cursor.Text = "🐶"
end)

crearAjuste("🐍 Cursor", function()
	cursor.Text = "🐍"
end)

crearAjuste("🦊 Cursor", function()
	cursor.Text = "🦊"
end)

crearAjuste("🐼 Cursor", function()
	cursor.Text = "🐼"
end)

-- =========================================================
-- BOLITA
-- =========================================================

local bolita = Instance.new("TextButton")
bolita.Name = "Bolita"
bolita.Size = UDim2.fromOffset(60, 60)
bolita.Position = UDim2.new(0, 20, 0.5, -30)
bolita.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
bolita.TextColor3 = Color3.new(1, 1, 1)
bolita.Text = "⌨️"
bolita.TextSize = 26
bolita.Visible = false
bolita.ZIndex = 500
bolita.Parent = gui

local bolitaCorner = Instance.new("UICorner")
bolitaCorner.CornerRadius = UDim.new(1, 0)
bolitaCorner.Parent = bolita

local bolitaStroke = Instance.new("UIStroke")
bolitaStroke.Color = Color3.fromRGB(110, 110, 110)
bolitaStroke.Thickness = 2
bolitaStroke.Parent = bolita

-- =========================================================
-- BOTÓN MINIMIZAR
-- =========================================================

local minimizar = Instance.new("TextButton")
minimizar.Name = "Minimizar"
minimizar.Size = UDim2.fromOffset(42, 32)
minimizar.Position = UDim2.new(1, -48, 0, 5)
minimizar.BackgroundColor3 = Color3.fromRGB(51, 51, 51)
minimizar.TextColor3 = Color3.new(1, 1, 1)
minimizar.Text = "●"
minimizar.TextSize = 18
minimizar.ZIndex = 150
minimizar.Parent = app

local minimizarCorner = Instance.new("UICorner")
minimizarCorner.CornerRadius = UDim.new(0, 8)
minimizarCorner.Parent = minimizar

minimizar.MouseButton1Click:Connect(function()
	app.Visible = false
	ajustes.Visible = false
	panel.Visible = false
	bolita.Visible = true
end)

bolita.MouseButton1Click:Connect(function()
	app.Visible = true
	ajustes.Visible = true
	bolita.Visible = false
end)

-- =========================================================
-- BOLITA ARRASTRABLE
-- =========================================================

local arrastrandoBolita = false
local inicioBolita = nil
local posicionInicialBolita = nil

bolita.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		arrastrandoBolita = true
		inicioBolita = input.Position
		posicionInicialBolita = bolita.Position
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if not arrastrandoBolita then
		return
	end

	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseMovement then

		local delta = input.Position - inicioBolita

		bolita.Position = UDim2.new(
			posicionInicialBolita.X.Scale,
			posicionInicialBolita.X.Offset + delta.X,
			posicionInicialBolita.Y.Scale,
			posicionInicialBolita.Y.Offset + delta.Y
		)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch
		or input.UserInputType == Enum.UserInputType.MouseButton1 then

		arrastrandoBolita = false
	end
end)

-- =========================================================
-- AJUSTES
-- =========================================================

ajustes.MouseButton1Click:Connect(function()
	panel.Visible = not panel.Visible
end)

-- =========================================================
-- POSICIÓN INICIAL
-- =========================================================

moverCursor(mouseX, mouseY)
actualizarPantalla()
aplicarTamaño(50)
