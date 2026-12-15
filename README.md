<app/src/main/java/com/jarvis/honorx6e/MainActivity.kt

package com.jarvis.honorx6e

import android.Manifest
import android.app.Activity
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.media.projection.MediaProjectionManager
import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.Button
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.NavigationBar
import androidx.compose.material3.NavigationBarItem
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SnackbarHost
import androidx.compose.material3.SnackbarHostState
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.material3.TopAppBar
import androidx.compose.material3.TopAppBarDefaults
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.sp
import androidx.core.content.ContextCompat
import androidx.lifecycle.viewmodel.compose.viewModel
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.currentBackStackEntryAsState
import androidx.navigation.compose.rememberNavController
import com.jarvis.honorx6e.core.security.PendingConfirmation
import com.jarvis.honorx6e.screencapture.ScreenCaptureService
import com.jarvis.honorx6e.ui.navigation.JarvisDestination
import com.jarvis.honorx6e.ui.screens.AgendaScreen
import com.jarvis.honorx6e.ui.screens.ConfiguracionScreen
import com.jarvis.honorx6e.ui.screens.ConversacionScreen
import com.jarvis.honorx6e.ui.screens.DispositivoScreen
import com.jarvis.honorx6e.ui.screens.DispositivosInteligentesScreen
import com.jarvis.honorx6e.ui.screens.DocumentosScreen
import com.jarvis.honorx6e.ui.screens.EscuelaScreen
import com.jarvis.honorx6e.ui.screens.InicioScreen
import com.jarvis.honorx6e.ui.screens.MemoriaScreen
import com.jarvis.honorx6e.ui.screens.ProyectosScreen
import com.jarvis.honorx6e.ui.theme.JarvisColors
import com.jarvis.honorx6e.ui.theme.JarvisTheme
import com.jarvis.honorx6e.ui.viewmodel.JarvisViewModel

class MainActivity : ComponentActivity() {
    @OptIn(ExperimentalMaterial3Api::class)
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            JarvisTheme {
                val vm: JarvisViewModel = viewModel()
                val navController = rememberNavController()
                val backStack by navController.currentBackStackEntryAsState()
                val currentRoute = backStack?.destination?.route ?: JarvisDestination.INICIO.route
                val connectionState by vm.connectionState.collectAsState()
                val pendingConfirmation by vm.pendingConfirmation.collectAsState()
                val statusBanner by vm.statusBanner.collectAsState()
                val snackbarHostState = remember { SnackbarHostState() }

                LaunchedEffect(statusBanner) {
                    statusBanner?.let {
                        snackbarHostState.showSnackbar(it)
                        vm.dismissBanner()
                    }
                }

                var pendingWakeMode = remember { false }
                val micPermissionLauncher = rememberLauncherForActivityResult(
                    ActivityResultContracts.RequestPermission()
                ) { granted ->
                    if (granted) vm.voiceEngine.startListening(pendingWakeMode)
                }

                val triggerMic: (Boolean) -> Unit = { wake ->
                    pendingWakeMode = wake
                    val hasPerm = ContextCompat.checkSelfPermission(
                        this,
                        Manifest.permission.RECORD_AUDIO
                    ) == PackageManager.PERMISSION_GRANTED
                    if (hasPerm) vm.voiceEngine.startListening(wake)
                    else micPermissionLauncher.launch(Manifest.permission.RECORD_AUDIO)
                }

                val screenCaptureLauncher = rememberLauncherForActivityResult(
                    ActivityResultContracts.StartActivityForResult()
                ) { res ->
                    if (res.resultCode == Activity.RESULT_OK && res.data != null) {
                        val serviceIntent = Intent(this, ScreenCaptureService::class.java).apply {
                            putExtra(ScreenCaptureService.EXTRA_RESULT_CODE, res.resultCode)
                            putExtra(ScreenCaptureService.EXTRA_RESULT_DATA, res.data)
                        }
                        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                            startForegroundService(serviceIntent)
                        } else {
                            startService(serviceIntent)
                        }
                    }
                }

                val docPicker = rememberLauncherForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
                    uri?.let { vm.loadDocumentUri(it) }
                }

                val imgPicker = rememberLauncherForActivityResult(ActivityResultContracts.GetContent()) { uri ->
                    uri?.let { vm.loadDocumentUri(it) }
                }

                Scaffold(
                    containerColor = JarvisColors.ObsidianBg,
                    snackbarHost = { SnackbarHost(snackbarHostState) },
                    topBar = {
                        TopAppBar(
                            title = {
                                val title = JarvisDestination.entries.firstOrNull { it.route == currentRoute }?.title ?: "JARVIS"
                                Text(title, color = JarvisColors.CyanAccent)
                            },
                            actions = {
                                TextButton(onClick = { navController.navigate(JarvisDestination.CONFIGURACION.route) }) {
                                    Text("Config", color = JarvisColors.CyanSoft)
                                }
                            },
                            colors = TopAppBarDefaults.topAppBarColors(containerColor = JarvisColors.DeepSurface)
                        )
                    },
                    bottomBar = {
                        NavigationBar(containerColor = JarvisColors.DeepSurface) {
                            JarvisDestination.primaryTabs.forEach { dest ->
                                NavigationBarItem(
                                    selected = currentRoute == dest.route,
                                    onClick = {
                                        navController.navigate(dest.route) {
                                            launchSingleTop = true
                                        }
                                    },
                                    icon = {},
                                    label = { Text(dest.title.take(10), fontSize = 11.sp, maxLines = 1) }
                                )
                            }
                        }
                    }
                ) { innerPadding ->
                    Column(modifier = Modifier.fillMaxSize().padding(innerPadding)) {
                        NavHost(navController = navController, startDestination = JarvisDestination.INICIO.route) {
                            composable(JarvisDestination.INICIO.route) {
                                InicioScreen(
                                    vm = vm,
                                    connectionState = connectionState,
                                    onNavigate = { navController.navigate(it.route) },
                                    onRequestMicPermissionAndListen = { triggerMic(false) }
                                )
                            }
                            composable(JarvisDestination.CONVERSACION.route) {
                                ConversacionScreen(vm, connectionState, triggerMic)
                            }
                            composable(JarvisDestination.MEMORIA.route) { MemoriaScreen(vm) }
                            composable(JarvisDestination.DISPOSITIVO.route) {
                                DispositivoScreen(
                                    vm = vm,
                                    onRequestScreenCapture = {
                                        val mpm = getSystemService(Context.MEDIA_PROJECTION_SERVICE) as MediaProjectionManager
                                        screenCaptureLauncher.launch(mpm.createScreenCaptureIntent())
                                    },
                                    onStopScreenCapture = {
                                        val stop = Intent(this@MainActivity, ScreenCaptureService::class.java).apply {
                                            action = ScreenCaptureService.ACTION_STOP_CAPTURE
                                        }
                                        startService(stop)
                                    }
                                )
                            }
                            composable(JarvisDestination.PROYECTOS.route) { ProyectosScreen(vm) }
                            composable(JarvisDestination.AGENDA.route) { AgendaScreen(vm) }
                            composable(JarvisDestination.ESCUELA.route) { EscuelaScreen(vm) }
                            composable(JarvisDestination.DOCUMENTOS.route) {
                                DocumentosScreen(
                                    vm = vm,
                                    onPickDocument = { docPicker.launch(arrayOf("text/*", "application/pdf")) },
                                    onPickImage = { imgPicker.launch("image/*") }
                                )
                            }
                            composable(JarvisDestination.DISPOSITIVOS_INTELIGENTES.route) {
                                DispositivosInteligentesScreen(vm)
                            }
                            composable(JarvisDestination.CONFIGURACION.route) { ConfiguracionScreen(vm) }
                        }
                    }

                    pendingConfirmation?.let { action ->
                        val (title, body) = when (action) {
                            is PendingConfirmation.SaveMemory ->
                                "Autorizar guardado en memoria" to "¿Desea guardar '${action.title}' en la categoría ${action.category}?"
                            is PendingConfirmation.DeleteMemory ->
                                "Confirmar eliminación" to "¿Eliminar permanentemente el recuerdo '${action.title}'?"
                            is PendingConfirmation.PrepareCall ->
                                "Confirmar llamada" to "¿Abrir el marcador telefónico para '${action.phoneOrContact}'?"
                            is PendingConfirmation.PrepareSms ->
                                "Confirmar mensaje" to "¿Preparar mensaje para '${action.recipient}'?"
                            is PendingConfirmation.OpenApp ->
                                "Abrir aplicación" to "¿Desea abrir ${action.appLabel}?"
                            is PendingConfirmation.WipeLocalData ->
                                "Borrar datos locales" to "¿Eliminar permanentemente: ${action.scopeLabel}?"
                        }
                        AlertDialog(
                            onDismissRequest = { vm.dismissPendingAction() },
                            title = { Text(title) },
                            text = { Text(body) },
                            confirmButton = {
                                Button(onClick = { vm.confirmPendingAction() }) { Text("Confirmar") }
                            },
                            dismissButton = {
                                TextButton(onClick = { vm.dismissPendingAction() }) { Text("Cancelar") }
                            }
                        )
                    }
                }
            }
        }
    }
}

Inicio

Conversación

Memoria

Agenda

Configuración