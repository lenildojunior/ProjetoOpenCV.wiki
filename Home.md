
## Alteração do Foco da câmera:<br/>
Dentro da classe <i>JavaCameraView</i> da biblioteca do opencv: Alterar de <i>Camera.Parameters.FOCUS_MODE_CONTINUOS_VIDEO</i> para <i>Camera.Parameter.FOCUS_MODE_FIXED</i>

<code>List<String> FocusModes = params.getSupportedFocusModes();
                    if (FocusModes != null && FocusModes.contains(Camera.Parameters.FOCUS_MODE_FIXED))
                    {
                        params.setFocusMode(Camera.Parameters.FOCUS_MODE_FIXED);
                    }
                   mCamera.setParameters(params);</code>
<br/>
url: https://developer.android.com/reference/android/hardware/Camera.Parameters.html#FOCUS_MODE_FIXED <br/>
url da postagem: https://nidesai.wordpress.com/2014/03/05/a-note-on-handling-auto-focus-in-your-camera-app/


## Configuração do Android studio com o opencv sdk 3.4.3:
<ol>

link: https://www.youtube.com/watch?v=VRLfzi5bdJs&list=PLF0BIlN2vd8uFaeuIn6OBnxfXMBXnGAI_
<li>Importar a pasta java</li>
<li>Alterar as versões dos argumentos compileSdkVersion  e buildToolsVersion no arquivo build.gradle da biblioteca do opencv
para a que consta no arquivo build.gradle do app.</li>
<li>Remover a informação de minskd do arquivo andoid.manifest.xml da biblioteca do opencv</li>
<li>Adicionar a dependência referente ao módulo do opencv:
	file -> project structure -> selecionar o módulo "app" ---> + opencv e ok.</li>
<li>baixar o android snk.</li>
<li>adicionar o caminho snk.dir=[caminho da pasta descompactada do android snk]</li>
<li>Sincronizar a s infomações com o graddle para buildar novamente</li>
</ol>