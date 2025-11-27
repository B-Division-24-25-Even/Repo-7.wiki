/**
 * =================================================================================
 * PROJECT: SHUVANSH HARBOUR LOGISTICS ENGINE
 * DESCRIPTION: High-performance terminal management system for coastal logistics.
 * AUTHOR: Shuvansh Truck Logistics Tech Team
 * VERSION: 1.0.0
 * * ALGORITHMS IMPLEMENTED:
 * 1. Bin Packing (First Fit): Efficiently allocates 20ft/40ft slots.
 * 2. Min-Heap (Priority Queue): Schedules trucks based on port deadlines.
 * 3. Dijkstra's Algorithm: Calculates shortest internal path to save fuel.
 * =================================================================================
 */

#include <iostream>
#include <vector>
#include <queue>
#include <string>
#include <limits>
#include <algorithm>
#include <iomanip> // For pretty printing

using namespace std;

// ==========================================
// MODULE 1: DATA MODELS
// ==========================================

struct Truck {
    int id;
    string driverName;
    string size; // "20ft" or "40ft"
    int portAppointmentTime; // Format: HHMM (e.g., 1430)

    Truck(int i, string n, string s, int t) 
        : id(i), driverName(n), size(s), portAppointmentTime(t) {}
};

// Comparator: Trucks with EARLIER appointment times get HIGHER priority
struct CompareTrucks {
    bool operator()(const Truck& t1, const Truck& t2) {
        return t1.portAppointmentTime > t2.portAppointmentTime;
    }
};

struct ParkingSlot {
    int slotID;
    string type; // "20ft" or "40ft"
    bool isOccupied;
    int currentTruckID;
};

// ==========================================
// MODULE 2: ROUTING ENGINE (Dijkstra)
// ==========================================

class InternalRouter {
    int V; // Number of nodes (Gates, Weighbridge, Bays)
    vector<vector<pair<int, int>>> adj; // Adjacency Graph

public:
    InternalRouter(int nodes) : V(nodes) {
        adj.resize(V);
    }

    // Add a road segment between two points
    void addEdge(int u, int v, int weight) {
        adj[u].push_back({v, weight});
        adj[v].push_back({u, weight}); // Bi-directional road
    }

    // Calculate shortest path from Entry Gate (Src) to Parking Bay (Dest)
    int getOptimizedDistance(int src, int dest) {
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        vector<int> dist(V, numeric_limits<int>::max());

        pq.push({0, src});
        dist[src] = 0;

        while (!pq.empty()) {
            int u = pq.top().second;
            int d = pq.top().first;
            pq.pop();

            if (d > dist[u]) continue;
            if (u == dest) return dist[dest];

            for (auto& edge : adj[u]) {
                int v = edge.first;
                int weight = edge.second;
                if (dist[u] + weight < dist[v]) {
                    dist[v] = dist[u] + weight;
                    pq.push({dist[v], v});
                }
            }
        }
        return dist[dest]; // Returns distance in meters
    }
};

// ==========================================
// MODULE 3: TERMINAL MANAGER (Core Logic)
// ==========================================

class ShuvanshHarbour {
private:
    vector<ParkingSlot> slots;
    priority_queue<Truck, vector<Truck>, CompareTrucks> exitQueue; // The Scheduler
    InternalRouter* router;
    int capacity;

public:
    ShuvanshHarbour(int cap) : capacity(cap) {
        // 1. Initialize Slots (Bin Packing Setup)
        // First 60% are 40ft (Big rigs), rest are 20ft
        for (int i = 0; i < capacity; i++) {
            string type = (i < capacity * 0.6) ? "40ft" : "20ft"; 
            slots.push_back({i + 100, type, false, -1}); // Slots start at ID 100
        }
        
        // 2. Initialize Graph (Digital Twin of the Terminal)
        // Node 0: Main Gate, Node 1: Weighbridge, Node 100+: Slots
        router = new InternalRouter(capacity + 200); 
        router->addEdge(0, 1, 50); // Gate to Weighbridge (50m)
        
        // Map slots to the road network
        for(int i = 0; i < capacity; i++) {
            // Simulated distance: Weighbridge(1) to Slot(ID)
            router->addEdge(1, slots[i].slotID, 20 + (i * 10)); 
        }
    }

    // ALGORITHM: First-Fit Bin Packing
    int findOptimalSlot(string truckSize) {
        for (auto& slot : slots) {
            if (!slot.isOccupied && slot.type == truckSize) {
                return slot.slotIndex(); // Helper to get index
            }
            // Fallback: Put 20ft truck in 40ft slot if urgent (Bin Packing optimization)
            if (!slot.isOccupied && slot.type == "40ft" && truckSize == "20ft") {
                 return slot.slotID;
            }
        }
        return -1;
    }
    
    // Helper to find index in vector by ID
    int getSlotIndexByID(int id) {
        for(int i=0; i<slots.size(); i++) {
            if(slots[i].slotID == id) return i;
        }
        return -1;
    }

    void checkInTruck(int truckID, string driver, string size, int apptTime) {
        cout << "\nProcessing Check-In for Truck #" << truckID << "..." << endl;
        
        int slotID = -1;
        int slotIdx = -1;

        // Run Bin Packing Logic
        for(int i=0; i<slots.size(); i++) {
            if (!slots[i].isOccupied && slots[i].type == size) {
                slotID = slots[i].slotID;
                slotIdx = i;
                break;
            }
        }

        if (slotID != -1) {
            // Commit Transaction
            slots[slotIdx].isOccupied = true;
            slots[slotIdx].currentTruckID = truckID;
            Truck newTruck(truckID, driver, size, apptTime);
            exitQueue.push(newTruck);

            // Run Routing Logic (Dijkstra)
            // 0 = Main Gate, slotID = Destination
            int distance = router->getOptimizedDistance(0, slotID);

            cout << "------------------------------------------------" << endl;
            cout << "✅ CHECK-IN SUCCESSFUL" << endl;
            cout << "------------------------------------------------" << endl;
            cout << "Allocated Bay  : " << slotID << " (" << size << ")" << endl;
            cout << "Optimal Path   : " << distance << " meters (Via Weighbridge)" << endl;
            cout << "Port Schedule  : " << apptTime << " Hours (Priority Set)" << endl;
            cout << "------------------------------------------------" << endl;
        } else {
            cout << "❌ ERROR: No available bays for " << size << " trucks." << endl;
        }
    }

    void dispatchNextTruck() {
        if (exitQueue.empty()) {
            cout << "\n[INFO] Terminal is empty. No trucks to dispatch." << endl;
            return;
        }

        // ALGORITHM: Extract Min (Priority Queue)
        Truck t = exitQueue.top();
        exitQueue.pop();

        // Release the slot
        for (auto& slot : slots) {
            if (slot.currentTruckID == t.id) {
                slot.isOccupied = false;
                slot.currentTruckID = -1;
                break;
            }
        }

        cout << "\n🚀 DISPATCHING PRIORITY TRUCK" << endl;
        cout << "-----------------------------" << endl;
        cout << "Truck ID       : " << t.id << endl;
        cout << "Driver         : " << t.driverName << endl;
        cout << "Appointment    : " << t.portAppointmentTime << " Hrs" << endl;
        cout << "Status         : Released to Port" << endl;
    }

    void showDashboard() {
        int occupied = 0;
        for (const auto& s : slots) if (s.isOccupied) occupied++;

        cout << "\n=== SHUVANSH HARBOUR DASHBOARD ===" << endl;
        cout << "Terminal Utilization : " << occupied << "/" << capacity << " Bays" << endl;
        cout << "Pending Dispatches   : " << exitQueue.size() << endl;
        
        if (!exitQueue.empty()) {
            cout << "NEXT UP: Truck #" << exitQueue.top().id 
                 << " (Appt: " << exitQueue.top().portAppointmentTime << ")" << endl;
        }
        cout << "==================================" << endl;
    }
};

// ==========================================
// MODULE 4: USER INTERFACE
// ==========================================

int main() {
    // Initialize Terminal with 10 slots for demo purposes
    ShuvanshHarbour terminal(10); 

    int choice;
    cout << "*************************************************" << endl;
    cout << "    SHUVANSH HARBOUR TRUCK LOGISTICS SYSTEM      " << endl;
    cout << "    'Secure Ground. Smarter Flow.'               " << endl;
    cout << "*************************************************" << endl;

    while (true) {
        cout << "\n[1] Check-In New Truck" << endl;
        cout << "[2] Dispatch Next Priority Truck" << endl;
        cout << "[3] View Live Dashboard" << endl;
        cout << "[4] Exit System" << endl;
        cout << ">> Select Option: ";
        cin >> choice;

        if (choice == 1) {
            int id, time;
            string name, size;
            cout << "Truck ID: "; cin >> id;
            cout << "Driver Name: "; cin >> name;
            cout << "Size (20ft/40ft): "; cin >> size;
            cout << "Port Appt Time (HHMM): "; cin >> time;
            terminal.checkInTruck(id, name, size, time);
        }
        else if (choice == 2) terminal.dispatchNextTruck();
        else if (choice == 3) terminal.showDashboard();
        else if (choice == 4) break;
        else cout << "Invalid Input." << endl;
    }

    return 0;
}