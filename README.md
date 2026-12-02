# SWYNEX AI Problem Design - Tiffin Center Order Classifier

## 1. User
Vijayawada lo unna oka Tiffin Center owner. Roju 100+ WhatsApp orders vasthayi.

## 2. Problem
Customer "2 idli, 1 vada parcel" ani pampithe, owner danini manual ga chadivi note chesukovali. Time waste avuthundhi, orders miss avuthunnayi.

## 3. Solution Idea
Message ni chadivi - Item Name, Quantity, Parcel / Dine-in ani automatic ga classify chese AI.

## 4. Data Source
Past 3 months WhatsApp chat - 500 messages. Telugu + English mix lo untayi.

## 5. Constraints
- Data chala thakkuva undhi (500 matrame)
- Telugu lo type chesina messages kuda untayi
- Spelling mistakes untayi - idly, idli, idlee

## 6. Evaluation
Manam 100 kotha messages tho test chestham. 85 kante ekkuva correct ga classify chesthe success anukuntam. Accuracy tho patu, order miss avvakudadhu ani chustham.
