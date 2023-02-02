**# Control Add-In - Objeto**
Permite adicionar funcionalidades customizadas ao Business Central. Um control addin é um controlador personalizável, ou elemento visual, para mostrar e modificar dados dentro de um iFrame ou uma página.

**# Control Add-In - Propriedades**
Na contrução do controlador devemos definir a propriedades 'Scripts' para incluir scripts no controlador. Os scripts podem ser ficheiros locais ou externos utilizando os protocolos HTTP/HTTPS. Com a propriedade 'startupScript' podemos chamar um script especial que é executado quando a página na qual foi impementado o controlador (Control Add-In), estas configurações inicializam o controlador. Com as propriedades 'Images' e 'StyleSheet', é possível especificar estilos adicionais ao controlador.

* [Images](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-images-property)
* [Scripts](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-scripts-property)
* [StartupScript](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-startupscript-property)
* [StyleSheets](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-stylesheets-property)
* [RecreateScript](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-recreatescript-property)
* [RefreshScript](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-refreshscript-property)

**# Control Add-In - Dimensões**

Os controladores podem ter dimensões fixas ou adaptar dinamicamente o espaço disponível no ecrã. As seguintes propriedades estão disponíveis para podermos especificar como o dimensionamento do controlador se deve comportar.
* [HorizontalShrink](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-horizontalshrink-property)
* [HorizontalStretch](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-horizontalstretch-property)
* [MinimumHeight](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-minimumheight-property)
* [MinimumWidth](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-minimumwidth-property)
* [MaximumHeight](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-maximumheight-property)
* [MaximumWidth](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-maximumwidth-property)
* [RequestedHeight](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-requestedheight-property)
* [RequestedWidth](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-requestedwidth-property)
* [VerticalShrink](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-verticalshrink-property)
* [VerticalStretch](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/properties/devenv-verticalstretch-property)

**# Considerações e Limitações**

Desenhar controladores que possam fornecer uma melhor experiência requerem algum planeamento adicional, desenho e implementação. A seguir são apresentadas considerações e limitações que nos ajudam a desenhar controladores que parecem perfeitamente integrados ao Business Central.
* Responder a eventos de toque para que os utilizadores (com dispositivos de que suportam toque) possam também utilizar o controlador.
* Criar conteúdo responsivo e fluído, redimensionar ou reorganizar naturalmente o controlador com base no espaço disponível.
* Utilizar as diretrizes de estilo para aplicar uma escolha de cores, tipos de letra e tamanhos de fonte que correspondam aos do Business Central. (Ver [Control Add-in Style Guide](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-control-addin-style))
* Adicionar tradução de idioma e outras localizações que correspondam ao idioma do utilizador atual no Business Central.
* Nas extensões do Business Central Online, não se faz referência a arquivos de fonte stylesheet pois as fontes não serão exibidas no cliente. Em vez disso podemos:
> Fazer referência aos arquivos stylesheet através de, por exemplo, uma CDN pública ou privada.
> Base64 para codificar as fontes e incluir as mesmas no arquivo CSS. 
