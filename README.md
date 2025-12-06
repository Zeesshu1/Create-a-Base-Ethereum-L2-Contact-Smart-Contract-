# Create-a-Base-Ethereum-L2-Contact-Smart-Contract-
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract ContactBook {
    struct Contact {
        string name;
        string email;
        string phone;
    }

    mapping(address => Contact[]) private contacts;

    event ContactAdded(address user, string name, string email, string phone);

    function addContact(string calldata name, string calldata email, string calldata phone) external {
        contacts[msg.sender].push(Contact(name, email, phone));
        emit ContactAdded(msg.sender, name, email, phone);
    }

    function getContacts() external view returns (Contact[] memory) {
        return contacts[msg.sender];
    }
}
Base-Deployed Remix (React) Frontend
import { useState } from "react";
import { ethers } from "ethers";

// Replace with your deployed contract address and ABI
const CONTRACT_ADDRESS = "0xYourContractAddress";
const CONTRACT_ABI = [
  {
    "inputs": [
      { "internalType": "string", "name": "name", "type": "string" },
      { "internalType": "string", "name": "email", "type": "string" },
      { "internalType": "string", "name": "phone", "type": "string" }
    ],
    "name": "addContact",
    "outputs": [],
    "stateMutability": "nonpayable",
    "type": "function"
  },
  {
    "inputs": [],
    "name": "getContacts",
    "outputs": [
      {
        "components": [
          { "internalType": "string", "name": "name", "type": "string" },
          { "internalType": "string", "name": "email", "type": "string" },
          { "internalType": "string", "name": "phone", "type": "string" }
        ],
        "internalType": "struct ContactBook.Contact[]",
        "name": "",
        "type": "tuple[]"
      }
    ],
    "stateMutability": "view",
    "type": "function"
  }
];

export default function Index() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [phone, setPhone] = useState("");
  const [contacts, setContacts] = useState<any[]>([]);

  const addContact = async () => {
    if (!window.ethereum) return alert("Please install MetaMask!");
    const provider = new ethers.BrowserProvider(window.ethereum);
    const signer = await provider.getSigner();
    const contract = new ethers.Contract(CONTRACT_ADDRESS, CONTRACT_ABI, signer);
    const tx = await contract.addContact(name, email, phone);
    await tx.wait();
    await getContacts();
    setName(""); setEmail(""); setPhone("");
  };

  const getContacts = async () => {
    if (!window.ethereum) return;
    const provider = new ethers.BrowserProvider(window.ethereum);
    const signer = await provider.getSigner();
    const contract = new ethers.Contract(CONTRACT_ADDRESS, CONTRACT_ABI, signer);
    const result = await contract.getContacts();
    setContacts(result);
  };

  return (
    <div style={{ padding: "2rem" }}>
      <h1>Contact Book</h1>
      <div>
        <input placeholder="Name" value={name} onChange={e=>setName(e.target.value)} />
        <input placeholder="Email" value={email} onChange={e=>setEmail(e.target.value)} />
        <input placeholder="Phone" value={phone} onChange={e=>setPhone(e.target.value)} />
        <button onClick={addContact}>Add Contact</button>
        <button onClick={getContacts} style={{marginLeft: '1em'}}>Refresh Contacts</button>
      </div>
      <ul>
        {contacts.map((c, idx) => (
          <li key={idx}>{c.name} | {c.email} | {c.phone}</li>
        ))}
      </ul>
    </div>
  );
}
