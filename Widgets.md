## 📝 **Documentação: Widgets do Flutter Utilizados no Protótipo do Aplicativo "Birds in Love"**

Os Widgets estão organizados por tela, com seus nomes oficiais do Flutter, função na interface e principais parâmetros.

---
![image](https://github.com/user-attachments/assets/a3e383d3-6abc-4bce-830e-37d0988b7dab)

### 🏠 **Tela Inicial (Home)**

1. **Scaffold**
   - Estrutura principal da tela (AppBar, Body, BottomNavigationBar).
   - `appBar`, `body`, `bottomNavigationBar`, `backgroundColor`

2. **AppBar**
   - Exibe logotipo e ícones de menu/favoritos.
   - `title`, `actions`, `backgroundColor`, `elevation`

3. **TextField**
   - Campo de busca de filmes.
   - `decoration`, `onChanged`, `style`, `controller`

4. **Card**
   - Para o filme em destaque.
   - `elevation`, `child`, `margin`, `shape`

5. **ElevatedButton**
   - Botões de categoria e "Destaques".
   - `child`, `onPressed`, `style`

6. **ListView**
   - Lista horizontal com filmes.
   - `scrollDirection`, `children`, `padding`, `physics`

7. **Image**
   - Imagens dos filmes.
   - `image`, `fit`, `width`/`height`, `color`

8. **Text**
   - Títulos e informações.
   - `data`, `style`, `textAlign`, `maxLines`

9. **BottomNavigationBar**
   - Navegação inferior (Home, Favoritos etc).
   - `items`, `currentIndex`, `onTap`, `selectedItemColor`

---


![image](https://github.com/user-attachments/assets/e8c3666a-c938-4c03-8241-eb0886021a5c)


### 🎝️ **Tela de Detalhes do Filme**

1. **Scaffold**
   - Estrutura da tela.
   - `appBar`, `body`, `backgroundColor`

2. **Image**
   - Imagem principal do filme.
   - `image`, `fit`, `width`/`height`, `color`

3. **Text**
   - Título, duração, nota, sinopse.
   - `data`, `style`, `textAlign`, `maxLines`

4. **Chip**
   - Tags de gênero.
   - `label`, `backgroundColor`, `onPressed`, `padding`

5. **IconButton**
   - Favoritar ou compartilhar.
   - `icon`, `onPressed`, `color`, `iconSize`

6. **SingleChildScrollView**
   - Permite rolar o conteúdo verticalmente.
   - `child`, `scrollDirection`, `physics`, `padding`

---
![image](https://github.com/user-attachments/assets/94ae34f9-a1d6-4736-b3c3-c18fe686d3b8)

### 📚 **Tela de Categorias**

1. **Scaffold**
   - Estrutura da tela.
   - `appBar`, `body`, `backgroundColor`

2. **GridView**
   - Grade com filmes por categoria.
   - `gridDelegate`, `children`, `padding`, `crossAxisSpacing`, `mainAxisSpacing`

3. **Card**
   - Cada filme na grade.
   - `elevation`, `child`, `margin`, `shape`

4. **Image**
   - Pôster dos filmes.
   - `image`, `fit`, `width`/`height`, `color`

5. **Text**
   - Títulos dos filmes.
   - `data`, `style`, `textAlign`, `maxLines`

---
![image](https://github.com/user-attachments/assets/71b25022-d91e-4d4f-8501-891e6c9cc09d)

### 🏆 **Tela de Ranking Semanal**

1. **Scaffold**
   - Estrutura da tela.
   - `appBar`, `body`, `backgroundColor`

2. **ListView**
   - Lista vertical com os filmes ranqueados.
   - `children`, `scrollDirection`, `padding`, `physics`

3. **ListTile**
   - Cada filme no ranking.
   - `leading`, `title`, `subtitle`, `onTap`

4. **Image**
   - Imagem do filme.
   - `image`, `fit`, `width`/`height`, `color`

5. **Text**
   - Número e título do ranking.
   - `data`, `style`, `textAlign`, `maxLines`

