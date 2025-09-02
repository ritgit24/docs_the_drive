# Frontend Documentation  

## Overview  
The frontend is built with **Next.js** and **Tailwind CSS**, providing a clean and responsive interface.  

Users can:  
- Upload files  
- Manage folders  
- Preview content  
- Query AI on stored files  
- Enjoy a smooth and user-friendly experience  

---

## UI Structure  

1. **Sidebar (Left Panel)**  : **Drive Logo** (HardDrive icon)  , **New Folder Button** → opens `InputModal` for folder creation and **FolderTree Component**  which displays navigable folder structure  

2. **Main Area (Right Panel)**  : **Header Banner**  : Gradient banner  , **Directory Header** : Shows current folder name  ,  **Go Up Button** → appears when not in `root/`, allows navigation one level up  , **Search Bar** → currently UI only (no backend integration yet)  

3. **InputModal** : Popup modal for creating a new folder  

4. **AIQueryBox**  : File preview window  , File delete option  and AI query interface for interacting with files  

6. **File Grid**  :  Displays files & folders using the `FileGrid` component  

---

## Actions  

 **Upload Button**  
  - Triggers a hidden `<input type="file" />` for selecting files to upload  

 **Folder Management**  
  - Create new folders via sidebar button  
  - Navigate between folders using FolderTree or Go Up button  

 **File Management**  
  - Preview file details  
  - Delete files directly from UI  

 **AI Query**  
  - Ask questions about stored files through the AIQueryBox  
