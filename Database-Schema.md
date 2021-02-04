[Database Schema Image](https://drawsql.app/app-academy-23/diagrams/lazy-dresser-1)

  ![Database Schema Image](https://github.com/tawnthanh/lazy-dresser/blob/main/wireframe/database-schema.png)

  ## 1. Users
  | Column | Type | Details |
  |--------|------|---------|
  |id      |serial|PK       |
  |username|string(50)|not null|
  |email|string(255)|not null|
  |hashedPassword|binary|not null|

  - One-to-many relationship association with "ClothingItems" table
  - One-to-many relationship association with "Outfits" table
  - One-to-many relationship association with "Closets" table

  ## 2. ItemTypes
  | Column | Type | Details |
  |--------|------|---------|
  |id      |serial|PK       |
  |type|string(50)|not null|

  - One-to-many relationship association with "ClothingItems" table

  ## 3. Fits
  | Column | Type | Details |
  |--------|------|---------|
  |id      |serial|PK       |
  |type|string(50)|not null|

  - One-to-many relationship association with "ClothingItems" table

  ## 4. Occasions
  | Column | Type | Details |
  |--------|------|---------|
  |id      |serial|PK       |
  |type|string(50)|not null|
  |description|string(1000)| |

  - One-to-many relationship association with "ClothingItems" table

  ## 4. ClothingItems
  | Column | Type | Details |
  |--------|------|---------|
  |id      |serial|PK       |
  |title|string(150)|not null|
  |description|string(1000)| |
  |imgUrl|string(1000)|not null |
  |primaryColor|string(50)|not null|
  |secondaryColor|string(50)|not null|
  |itemTypeId|int|not null, FK ("ItemTypes")|
  |fitId|int|not null, FK ("Fits")|
  |userId|int|not null, FK ("Users")|
  |occasionId|int|not null, FK ("Occasions")|

  - One-to-many relationship association with "Users" table
  - One-to-many relationship association with "ItemTypes" table
  - One-to-many relationship association with "Fits" table
  - One-to-many relationship association with "Occasions" table
  - Many-to-many relationship association with "Outfits" table through "OutfitList"

  ## 5. Outfits
  | Column | Type | Details |
  |--------|------|---------|
  |id      |serial|PK       |
  |title|string(150)|not null|
  |description|string(1000)| |
  |userId|int|not null, FK ("Users")|

  - One-to-many relationship association with "Users" table
  - Many-to-many relationship association with "ClothingItems" table through "OutfitList"
  - Many-to-many relationship association with "Closets" table through "ClosetOutfits"

  ## 6. OutfitList
  | Column | Type | Details |
  |--------|------|---------|
  |id      |serial|PK       |
  |clothingItemId|int|not null, FK ("ClothingItems")|
  |outfitId|int|not null, FK ("Outfits")|

  ## 7. Closets (Bonus Feature Table)
  | Column | Type | Details |
  |--------|------|---------|
  |id      |serial|PK       |
  |title|string(150)|not null|
  |description|string(1000)| |
  |outfitId|int|not null, FK ("Outfits")|
  |occasionId|int|not null, FK ("Occasions")|
  |userId|int|not null, FK ("Users")|

  - One-to-many relationship association with "Users" table
  - One-to-many relationship association with "Occasions" table
  - Many-to-many relationship association with "Outfits" table through "ClosetOutfits"

## 8. ClosetOutfit (Bonus Feature Table)
| Column | Type | Details |
|--------|------|---------|
|id      |serial|PK       |
|closetId|int|not null, FK ("Closets")|
|outfitId|int|not null, FK ("Outfits")|
