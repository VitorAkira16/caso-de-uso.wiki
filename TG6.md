<img width="1359" height="1600" alt="image" src="https://github.com/user-attachments/assets/89e3a23e-40dd-442e-8c95-745ccc9eca2e" />





<html>
<body>
<!--StartFragment--><div class="markdown-heading" style="box-sizing: border-box; position: relative; color: rgb(240, 246, 252); font-family: &quot;Mona Sans VF&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans Backtick Fix&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 class="heading-element" style="box-sizing: border-box; margin: 24px 0px 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; border-bottom: 1.33333px solid rgba(61, 68, 77, 0.7); padding-bottom: 0.3em;">Padrões GRASP Aplicados</h2><a id="user-content-padrões-grasp-aplicados" class="anchor" aria-label="Permalink: Padrões GRASP Aplicados" href="https://github.com/jvalmeidas/cabe-udos/wiki/TG6#padr%C3%B5es-grasp-aplicados" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(68, 147, 248); text-decoration: none; float: left; padding-right: 4px; margin: auto; line-height: 1; text-underline-offset: 0.2rem; border-radius: 6px; opacity: 0; justify-content: center; align-items: center; width: 28px; height: 28px; display: flex; position: absolute; top: 19.25px; left: -28px; transform: translateY(calc(-50% - 0.3rem));"><svg data-component="Octicon" class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div><p style="box-sizing: border-box; margin: 0px 0px 16px; color: rgb(240, 246, 252); font-family: &quot;Mona Sans VF&quot;, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans Backtick Fix&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">A organização dos pacotes reflete diretamente os padrões GRASP descritos no TG4:</p>
Padrão | Onde foi aplicado
-- | --
Controller | Camada de Aplicação – cada controlador coordena um caso de uso
Information Expert | Camada de Negócio – cada entidade gerencia seus próprios dados
Low Coupling | Dependências apenas entre camadas adjacentes
High Cohesion | Cada pacote possui uma única responsabilidade bem definida
Creator | ControladorDespesa delega a criação da despesa à camada de Negócio

<!--EndFragment-->
</body>
</html>