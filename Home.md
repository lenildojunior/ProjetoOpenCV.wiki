
Alteração do Foco da câmera:<br/>
Dentro da classe <i>JavaCameraView</i> da biblioteca do opencv: Alterar de <i>Camera.Parameters.FOCUS_MODE_CONTINUOS_VIDEO</i> para <i>Camera.Parameter.FOCUS_MODE_FIXED</i>

<code>List<String> FocusModes = params.getSupportedFocusModes();
                    if (FocusModes != null && FocusModes.contains(Camera.Parameters.FOCUS_MODE_FIXED))
                    {
                        params.setFocusMode(Camera.Parameters.FOCUS_MODE_FIXED);
                    }
                   mCamera.setParameters(params);</code>
<br/>
url: https://developer.android.com/reference/android/hardware/Camera.Parameters.html#FOCUS_MODE_FIXED
url da postagem: https://nidesai.wordpress.com/2014/03/05/a-note-on-handling-auto-focus-in-your-camera-app/