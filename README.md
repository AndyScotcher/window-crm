
import React, { useState, useEffect } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { motion } from "framer-motion";
import { initializeApp } from "firebase/app";
import { getFirestore, collection, addDoc, onSnapshot, updateDoc, doc } from "firebase/firestore";
const firebaseConfig = {

  apiKey: "AIzaSyA1QGYf3VLdo1upSngIX6TAM5f3nOtzr-Y",

  authDomain: "emereo-crm.firebaseapp.com",

  projectId: "emereo-crm",

  storageBucket: "emereo-crm.firebasestorage.app",

  messagingSenderId: "188584640997",

  appId: "1:188584640997:web:9dc070917f16fb5079af0c",

  measurementId: "G-T73XNZEPPW"

};


const app = initializeApp(firebaseConfig);
const db = getFirestore(app);


export default function CRMApp() {
  const [customers, setCustomers] = useState([]);
  const [form, setForm] = useState({
    name: "",
    phone: "",
    email: "",
    address: "",
    job: "",
    quote: "",
    date: "",
    deposit: "",
    paid: false
  });
  const [search, setSearch] = useState("");
  const [selectedDoc, setSelectedDoc] = useState(null);

  const company = {
    name: "Emereo Ltd",
    address: "UNit 13 Denard Industrial Estate, Tanyard Road, Milnsbridge, Huddersfield, HD3 4NB",
    phone: "01484 792203",
    email: "info@emereo.co.uk"
  };


  // 🔄 REALTIME SYNC
  useEffect(() => {
    const unsub = onSnapshot(collection(db, "customers"), (snap) => {
      setCustomers(snap.docs.map(doc => ({ id: doc.id, ...doc.data() })));
    });
    return () => unsub();
  }, []);

  // ➕ ADD CUSTOMER (CLOUD)
  const addCustomer = async () => {
    if (!form.name || !form.phone) return;


    await addDoc(collection(db, "customers"), {
      ...form,
      status: "Lead",
      invoiceNo: "INV-" + Date.now()
    });


    setForm({ name: "", phone: "", email: "", address: "", job: "", quote: "", date: "", deposit: "", paid: false });
  };

  // 🔄 UPDATE STATUS / PAID
  const updateCustomer = async (id, updates) => {
    const ref = doc(db, "customers", id);
    await updateDoc(ref, updates);
  };

  const filteredCustomers = customers.filter(c =>
    c.name?.toLowerCase().includes(search.toLowerCase()) ||
    c.phone?.includes(search)
  );

  const totalRevenue = customers
    .filter(c => c.status === "Installed")
    .reduce((sum, c) => sum + Number(c.quote || 0), 0);

  const generatePrint = () => window.print();

  return (
    <div className="p-6 grid gap-6">
      <h1 className="text-2xl font-bold">Window Installer CRM (Cloud)</h1>
      <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
        <Card><CardContent className="p-4">Jobs: {customers.length}</CardContent></Card>
        <Card><CardContent className="p-4">Installed: {customers.filter(c => c.status === "Installed").length}</CardContent></Card>
        <Card><CardContent className="p-4">Revenue: £{totalRevenue}</CardContent></Card>
        <Card><CardContent className="p-4">Unpaid: {customers.filter(c => !c.paid).length}</CardContent></Card>
      </div>

      <Card className="p-4">
        <h2 className="text-lg mb-2">Add Job</h2>
        <div className="grid gap-2">
          {Object.keys(form).map(key => (
            key !== "paid" && (
              <Input
                key={key}
                placeholder={key}
                type={key === "date" ? "date" : "text"}
                value={form[key]}
                onChange={e => setForm({ ...form, [key]: e.target.value })}
              />
            )
          ))}
          <Button onClick={addCustomer}>Add</Button>
        </div>
      </Card>

      <Input placeholder="Search..." value={search} onChange={e => setSearch(e.target.value)} />
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        {["Lead", "Quoted", "Installed"].map(status => (
          <Card key={status}>
            <CardContent>
              <h2 className="font-semibold mb-2">{status}</h2>
              {filteredCustomers.filter(c => c.status === status).map(c => (
                <motion.div key={c.id} className="p-2 border rounded-xl mb-2">
                  <p>{c.name}</p>
                  <p>£{c.quote}</p>
                  <p>{c.paid ? "✅ Paid" : "❌ Unpaid"}</p>


                  <div className="flex gap-2 flex-wrap mt-2">
                    <Button size="sm" onClick={() => updateCustomer(c.id, { paid: !c.paid })}>Paid</Button>
                    <Button size="sm" onClick={() => updateCustomer(c.id, { status: "Installed" })}>Install</Button>
                    <Button size="sm" onClick={() => setSelectedDoc({ ...c, type: "invoice" })}>Invoice</Button>
                  </div>
                </motion.div>
              ))}
            </CardContent>
          </Card>
        ))}
      </div>

      {selectedDoc && (
        <div className="fixed inset-0 bg-white p-10">
          <div className="max-w-xl mx-auto">
            <h2>{selectedDoc.type}</h2>
            <p>{company.name}</p>
            <p>{selectedDoc.name}</p>
            <p>Total: £{selectedDoc.quote}</p>
            <Button onClick={generatePrint}>Print PDF</Button>
            <Button onClick={() => setSelectedDoc(null)}>Close</Button>          </div>
        </div>
      )}
    </div>
  );
}
