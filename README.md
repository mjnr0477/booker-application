booker/
 ┣ 📂assets/
 ┣ 📂components/
 ┣ 📂screens/
 ┣ 📜App.js
 ┣ 📜firebase.js
 ┣ 📜package.json
{
  "name": "booker",
  "version": "1.0.0",
  "main": "node_modules/expo/AppEntry.js",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web"
  },
  "dependencies": {
    "expo": "~52.0.0",
    "expo-status-bar": "~2.0.0",
    "firebase": "^11.0.0",
    "react": "18.2.0",
    "react-native": "0.76.0",
    "react-navigation": "^4.4.4",
    "@react-navigation/native": "^6.1.18",
    "@react-navigation/native-stack": "^6.10.0"
  }
}
// firebase.js
import { initializeApp } from "firebase/app";
import { getFirestore } from "firebase/firestore";
import { getAuth } from "firebase/auth";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_APP.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_APP.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};

const app = initializeApp(firebaseConfig);
export const db = getFirestore(app);
export const auth = getAuth(app);
import React from "react";
import { NavigationContainer } from "@react-navigation/native";
import { createNativeStackNavigator } from "@react-navigation/native-stack";
import HomeScreen from "./screens/HomeScreen";
import EntertainmentScreen from "./screens/EntertainmentScreen";
import LiveScreen from "./screens/LiveScreen";
import { StatusBar } from "expo-status-bar";

const Stack = createNativeStackNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <StatusBar style="auto" />
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Entertainment" component={EntertainmentScreen} />
        <Stack.Screen name="Live" component={LiveScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
import React from "react";
import { View, Text, Button, StyleSheet } from "react-native";

export default function HomeScreen({ navigation }) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>📚 Booker</Text>
      <Text style={styles.subtitle}>Welcome to your world of words</Text>

      <View style={styles.buttons}>
        <Button
          title="Go to Entertainment"
          onPress={() => navigation.navigate("Entertainment")}
        />
        <Button title="Go Live" onPress={() => navigation.navigate("Live")} />
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, alignItems: "center", justifyContent: "center", backgroundColor: "#fff" },
  title: { fontSize: 32, fontWeight: "bold", marginBottom: 10 },
  subtitle: { fontSize: 18, marginBottom: 30 },
  buttons: { gap: 15 }
});
import React from "react";
import { View, Text, Button, StyleSheet, ScrollView } from "react-native";

export default function EntertainmentScreen({ navigation }) {
  const shows = [
    { title: "The Quiet Fire", desc: "A story of awakening and courage." },
    { title: "Shadow Lines", desc: "A mystery about truth and time." },
    { title: "The Spark", desc: "Inspired by the Stay Wake vision." }
  ];

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.header}>🎭 Entertainment Zone</Text>
      {shows.map((s, i) => (
        <View key={i} style={styles.card}>
          <Text style={styles.title}>{s.title}</Text>
          <Text>{s.desc}</Text>
        </View>
      ))}
      <Button title="Back Home" onPress={() => navigation.navigate("Home")} />
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { padding: 20, alignItems: "center" },
  header: { fontSize: 26, fontWeight: "bold", marginBottom: 20 },
  card: {
    width: "90%",
    backgroundColor: "#f0f0f0",
    borderRadius: 10,
    padding: 15,
    marginBottom: 15
  },
  title: { fontWeight: "bold", fontSize: 18 }
});
import React, { useState } from "react";
import { View, Text, TextInput, Button, FlatList, StyleSheet } from "react-native";

export default function LiveScreen({ navigation }) {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState("");

  const sendMessage = () => {
    if (input.trim().length > 0) {
      setMessages([...messages, { id: Date.now().toString(), text: input }]);
      setInput("");
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.header}>🔴 Live Chat</Text>
      <FlatList
        data={messages}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => <Text style={styles.message}>{item.text}</Text>}
      />
      <TextInput
        style={styles.input}
        placeholder="Type your message..."
        value={input}
        onChangeText={setInput}
      />
      <Button title="Send" onPress={sendMessage} />
      <Button title="Back Home" onPress={() => navigation.navigate("Home")} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 20 },
  header: { fontSize: 24, fontWeight: "bold", marginBottom: 10 },
  input: {
    borderWidth: 1,
    borderColor: "#ccc",
    borderRadius: 8,
    padding: 10,
    marginTop: 10,
    marginBottom: 10
  },
  message: { padding: 8, borderBottomWidth: 0.5, borderColor: "#ddd" }
});
npm install
npx expo start
# booker-application
workspace application
