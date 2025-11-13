# Catálogo de Serviços de TI - Versão HTML/CSS/JavaScript

Um catálogo de serviços profissional e responsivo desenvolvido com HTML5, CSS3 e JavaScript puro. Sem dependências externas, pronto para rodar em qualquer navegador.

## 📋 Estrutura do Projeto

```
catalogo_html/
├── index.html          # Página inicial (Home)
├── catalogo.html       # Página de catálogo com listagem de serviços
├── servico1.html       # Detalhes do Serviço 1 (Gestão de Rede e Conectividade)
├── servico2.html       # Detalhes do Serviço 2 (Monitoramento da Rede)
├── styles.css          # Estilos CSS responsivos
├── script.js           # Funcionalidades JavaScript
└── README.md           # Este arquivo
```

## 🚀 Como Usar

### Opção 1: Abrir Diretamente no Navegador

1. Extraia os arquivos em uma pasta
2. Clique duas vezes no arquivo `index.html`
3. O site abrirá no seu navegador padrão

### Opção 2: Usar um Servidor Local (Recomendado)

#### Com Python 3:
```bash
cd catalogo_html
python -m http.server 8000
```
Acesse: `http://localhost:8000`

#### Com Python 2:
```bash
cd catalogo_html
python -m SimpleHTTPServer 8000
```
Acesse: `http://localhost:8000`

#### Com Node.js (http-server):
```bash
npm install -g http-server
cd catalogo_html
http-server
```
Acesse: `http://localhost:8080`

#### Com PHP:
```bash
cd catalogo_html
php -S localhost:8000
```
Acesse: `http://localhost:8000`

## 📄 Páginas Disponíveis

### 1. **Home** (`index.html`)
- Apresentação da empresa
- Seção de features principais
- Call-to-action para explorar serviços

### 2. **Catálogo** (`catalogo.html`)
- Listagem dos dois serviços
- Cards com destaques de cada serviço
- Links para detalhes

### 3. **Serviço 1** (`servico1.html`)
**Gestão de Rede e Conectividade**
- Visão geral do serviço
- Requisitos funcionais (RF)
- Requisitos não-funcionais (RNF)
- Tecnologias utilizadas
- Equipe necessária
- Métricas principais

### 4. **Serviço 2** (`servico2.html`)
**Monitoramento da Rede**
- Visão geral do serviço
- Requisitos funcionais (RF)
- Requisitos não-funcionais (RNF)
- Tecnologias utilizadas
- Equipe necessária
- Métricas principais

## 🎨 Características

- **Responsivo**: Funciona perfeitamente em desktop, tablet e mobile
- **Sem Dependências**: Apenas HTML, CSS e JavaScript puro
- **Rápido**: Carregamento otimizado
- **Acessível**: Semântica HTML5 apropriada
- **Moderno**: Design profissional e limpo
- **SEO-Friendly**: Estrutura otimizada para buscadores

## 🛠️ Funcionalidades JavaScript

- Menu mobile responsivo
- Smooth scroll
- Animações ao scroll
- Lazy loading de imagens
- Validação de formulários
- Botão "Voltar ao Topo"
- Analytics (pronto para integração)
- Performance monitoring

## 🎯 Cores Utilizadas

- **Azul Primário**: `#2563eb` - Serviço 1 (Gestão de Rede)
- **Roxo Secundário**: `#7c3aed` - Serviço 2 (Monitoramento)
- **Verde**: `#10b981` - Sucesso/Checkmarks
- **Cinza**: Escala de cinzas para texto e backgrounds

## 📱 Breakpoints Responsivos

- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: até 767px
- **Small Mobile**: até 480px

## 🔧 Personalização

### Alterar Cores
Edite as variáveis CSS no topo do arquivo `styles.css`:

```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #7c3aed;
    /* ... outras cores ... */
}
```

### Alterar Conteúdo
Edite os arquivos HTML diretamente com seu editor de texto favorito:
- VSCode
- Sublime Text
- Notepad++
- Qualquer editor de texto

### Adicionar Novas Páginas
1. Crie um novo arquivo `.html`
2. Copie a estrutura de um arquivo existente
3. Modifique o conteúdo
4. Atualize os links de navegação

## 📊 Informações dos Serviços

### Serviço 1: Gestão de Rede e Conectividade
- **Disponibilidade**: 99,8%
- **Latência Média**: ≤ 55 ms
- **Tempo de Restauração**: ≤ 2 horas
- **Tecnologias**: OpenDaylight, Prometheus, Vector, Grafana

### Serviço 2: Monitoramento da Rede
- **Disponibilidade**: ≥ 99,5%
- **MTTR**: ≤ 10 minutos
- **Utilização de CPU**: < 75%
- **Tecnologias**: eBPF/XDP, Zabbix, Telegram API, AWS

## 🌐 Hospedagem

Este site pode ser hospedado em:
- GitHub Pages (gratuito)
- Netlify (gratuito)
- Vercel (gratuito)
- Qualquer servidor web (Apache, Nginx, etc.)

### Exemplo com GitHub Pages:
1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Ative GitHub Pages nas configurações
4. Seu site estará disponível em `https://seu-usuario.github.io/seu-repositorio`

## 📝 Licença

Este projeto é fornecido como está, sem restrições de uso.

## 👨‍💻 Desenvolvido por

CatálogoTI - Soluções de TI Profissionais

## 📞 Suporte

Para dúvidas ou sugestões, entre em contato através do formulário de contato no site.

---

**Versão**: 1.0.0  
**Última Atualização**: Novembro 2024  
**Compatibilidade**: Todos os navegadores modernos (Chrome, Firefox, Safari, Edge)
