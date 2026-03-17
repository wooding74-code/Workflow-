import React, { useState, useEffect, useRef } from 'react';
import { StyleSheet, Text, View, Button, TextInput, FlatList, Alert, TouchableOpacity } from 'react-native';
import { Camera, CameraView } from 'expo-camera';

export default function App() {
  // --- STATE MANAGEMENT ---
  const [hasPermission, setHasPermission] = useState(null);
  const [scanned, setScanned] = useState(false);
  
  // Simulating a database pull of up to 1000 items
  const [expectedItems, setExpectedItems] = useState(['ORD-001', 'ORD-002', 'ORD-003']); 
  const [scannedItems, setScannedItems] = useState([]);
  
  // UI States
  const [comment, setComment] = useState('');
  const [isTakingPhoto, setIsTakingPhoto] = useState(false);
  const cameraRef = useRef(null);

  // --- PERMISSIONS ---
  useEffect(() => {
    const getBarCodeScannerPermissions = async () => {
      const { status } = await Camera.requestCameraPermissionsAsync();
      setHasPermission(status === 'granted');
    };
    getBarCodeScannerPermissions();
  }, []);

  // --- CORE LOGIC ---

  // 1. Barcode Scanning
  const handleBarCodeScanned = ({ type, data }) => {
    setScanned(true);
    if (expectedItems.includes(data) && !scannedItems.includes(data)) {
      setScannedItems(prev => [...prev, data]);
      Alert.alert("Success", `Item ${data} logged as found!`);
    } else if (scannedItems.includes(data)) {
      Alert.alert("Duplicate", `Item ${data} was already scanned.`);
    } else {
      Alert.alert("Error", `Item ${data} is not in the current 1000-item batch.`);
    }
  };

  // 2. Missing Item Logic
  const missingItems = expectedItems.filter(item => !scannedItems.includes(item));

  // 3. Replacement & Camera Trigger
  const handleReplaceAction = (itemId) => {
    Alert.alert(
      "Replace Item",
      `Are you replacing ${itemId} due to damage?`,
      [
        { text: "Item Found Instead", onPress: () => setScannedItems(prev => [...prev, itemId]) },
        { text: "Take Damage Photo", onPress: () => setIsTakingPhoto(true) },
        { text: "Cancel", style: "cancel" }
      ]
    );
  };

  // 4. Photo with Timestamp
  const takePicture = async () => {
    if (cameraRef.current) {
      const photo = await cameraRef.current.takePictureAsync();
      const timestamp = new Date().toLocaleString(); 
      
      console.log("Photo URI:", photo.uri);
      console.log("Timestamp:", timestamp);
      console.log("Comment attached:", comment);

      Alert.alert("Photo Saved", `Image captured with timestamp: ${timestamp}`);
      setIsTakingPhoto(false);
      setComment(''); 
    }
  };

  // --- RENDERING ---
  if (hasPermission === null) return <Text>Requesting camera permission...</Text>;
  if (hasPermission === false) return <Text>No access to camera</Text>;

  // Render Camera View for Damage Photo
  if (isTakingPhoto) {
    return (
      <View style={styles.container}>
        <CameraView style={styles.camera} ref={cameraRef} facing="back" />
        <TextInput 
          style={styles.input} 
          placeholder="Leave a comment about the damage..." 
          value={comment}
          onChangeText={setComment}
        />
        <TouchableOpacity style={styles.primaryBtn} onPress={takePicture}>
            <Text style={styles.primaryBtnText}>Snap Photo & Order Replacement</Text>
        </TouchableOpacity>
        <TouchableOpacity style={styles.cancelBtn} onPress={() => setIsTakingPhoto(false)}>
            <Text style={styles.cancelBtnText}>Cancel</Text>
        </TouchableOpacity>
      </View>
    );
  }

  // Render Main Dashboard
  return (
    <View style={styles.container}>
      <View style={styles.headerContainer}>
        <Text style={styles.headerText}>WMS Scanner & RMA</Text>
      </View>
      
      {/* Scanner Section */}
      <View style={styles.scannerContainer}>
        <CameraView
          style={StyleSheet.absoluteFillObject}
          onBarcodeScanned={scanned ? undefined : handleBarCodeScanned}
          barcodeScannerSettings={{ barcodeTypes: ["qr", "ean13", "code128"] }}
        />
        {scanned && (
            <TouchableOpacity style={styles.scanNextBtn} onPress={() => setScanned(false)}>
                <Text style={styles.scanNextBtnText}>Tap to Scan Next Item</Text>
            </TouchableOpacity>
        )}
      </View>

      {/* Dashboard Section */}
      <View style={styles.dashboard}>
        <Text style={styles.stats}>Batch Progress: {scannedItems.length} / {expectedItems.length}</Text>
        <Text style={styles.subHeader}>Missing Items:</Text>
        
        <FlatList
          data={missingItems}
          keyExtractor={(item) => item}
          renderItem={({ item }) => (
            <View style={styles.listItem}>
              <Text style={styles.itemText}>{item}</Text>
              <TouchableOpacity style={styles.resolveBtn} onPress={() => handleReplaceAction(item)}>
                <Text style={styles.resolveBtnText}>Resolve</Text>
              </TouchableOpacity>
            </View>
          )}
        />
      </View>

      {/* Chatbot Placeholder */}
      <TouchableOpacity style={styles.chatButton} onPress={() => Alert.alert("Chat", "Opening Live Support...")}>
        <Text style={styles.chatText}>💬 Support</Text>
      </TouchableOpacity>
    </View>
  );
}

// --- STYLING ---
const IKEA_BLUE = '#0058A3';
const IKEA_YELLOW = '#FBD914';

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#f0f4f8' },
  
  // Header
  headerContainer: { backgroundColor: IKEA_BLUE, paddingTop: 50, paddingBottom: 20, alignItems: 'center', elevation: 4 },
  headerText: { fontSize: 24, fontWeight: '900', color: IKEA_YELLOW, letterSpacing: 1 },
  
  // Scanner
  scannerContainer: { flex: 1, overflow: 'hidden', borderRadius: 10, margin: 15, backgroundColor: 'black', borderWidth: 3, borderColor: IKEA_BLUE },
  scanNextBtn: { position: 'absolute', bottom: 20, alignSelf: 'center', backgroundColor: IKEA_YELLOW, padding: 15, borderRadius: 8 },
  scanNextBtnText: { color: IKEA_BLUE, fontWeight: 'bold', fontSize: 16 },
  
  // Dashboard & Lists
  dashboard: { flex: 1.5, paddingHorizontal: 20 },
  stats: { fontSize: 18, fontWeight: 'bold', color: IKEA_BLUE, marginBottom: 10 },
  subHeader: { fontSize: 18, fontWeight: 'bold', marginBottom: 10, color: '#333' },
  listItem: { flexDirection: 'row', justifyContent: 'space-between', padding: 15, backgroundColor: '#fff', marginBottom: 10, borderRadius: 8, borderWidth: 2, borderColor: IKEA_BLUE, elevation: 2 },
  itemText: { fontSize: 18, alignSelf: 'center', fontWeight: 'bold', color: IKEA_BLUE },
  
  // Buttons
  resolveBtn: { backgroundColor: IKEA_YELLOW, paddingVertical: 10, paddingHorizontal: 20, borderRadius: 5 },
  resolveBtnText: { color: IKEA_BLUE, fontWeight: 'bold', fontSize: 16 },
  primaryBtn: { backgroundColor: IKEA_BLUE, padding: 15, marginHorizontal: 10, borderRadius: 5, alignItems: 'center', marginTop: 10 },
  primaryBtnText: { color: IKEA_YELLOW, fontWeight: 'bold', fontSize: 16 },
  cancelBtn: { backgroundColor: '#e74c3c', padding: 15, marginHorizontal: 10, borderRadius: 5, alignItems: 'center', marginTop: 10 },
  cancelBtnText: { color: 'white', fontWeight: 'bold', fontSize: 16 },
  
  // Camera & Inputs
  camera: { flex: 1, width: '100%' },
  input: { height: 60, borderColor: IKEA_BLUE, borderWidth: 2, margin: 10, padding: 15, backgroundColor: 'white', fontSize: 16, borderRadius: 5 },
  
  // Floating Chat Button
  chatButton: { position: 'absolute', bottom: 30, right: 30, backgroundColor: IKEA_YELLOW, padding: 15, borderRadius: 30, elevation: 5, borderWidth: 2, borderColor: IKEA_BLUE },
  chatText: { color: IKEA_BLUE, fontWeight: '900', fontSize: 16 }
});
