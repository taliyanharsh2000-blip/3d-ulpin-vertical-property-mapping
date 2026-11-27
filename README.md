# 3D ULPIN Generation and Vertical Property Mapping System

An academic full-stack Node.js project demonstrating 3D parcel identification and vertical property mapping.

## Features

- JWT-based registration and login
- MongoDB property and vertical-unit records
- Generated parent parcel and child unit identifiers
- 3D building/floor visualization using Three.js
- Search by parcel name, owner, parcel code or ULPIN
- Basic 3D topology checks: invalid dimensions, unit footprint outside parcel, and overlapping unit volumes
- Dashboard statistics and demo seed data

> **Important:** The U3D identifier is a proposed academic/demo format. It is not an official government ULPIN. The geometry model uses simplified local Cartesian coordinates in metres and is not a legally authoritative cadastral survey.

## Requirements

- Node.js 18 or newer
- npm
- MongoDB Community Server running locally, or a MongoDB Atlas connection string

## Installation

1. Extract the project ZIP and open its folder in VS Code.
2. Open a terminal in the project directory.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Copy `.env.example` to `.env` and update `MONGODB_URI` and `JWT_SECRET`.
5. Start MongoDB.
6. Insert demo data:

   ```bash
   npm run seed
   ```

7. Start the application:

   ```bash
   npm run dev
   ```

8. Open `http://localhost:5000`.

### Demo account

- Email: `demo@ulpin.local`
- Password: `DemoPass123!`

The seed command creates this account and one sample property only if no properties exist.

## API overview

All property routes require `Authorization: Bearer <token>`.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | API health |
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Login |
| GET | `/api/properties` | List/search properties |
| POST | `/api/properties` | Register parcel and units |
| GET | `/api/properties/stats` | Dashboard counts |
| GET | `/api/properties/:id` | Property details |
| GET | `/api/properties/by-ulpin/:ulpin` | Find parcel or vertical unit |
| POST | `/api/properties/:id/validate` | Re-run topology validation |
| DELETE | `/api/properties/:id` | Delete a property |

## Example property payload

```json
{
  "parcelName": "Green Heights",
  "parcelCode": "GH-001",
  "ownerName": "Aarav Sharma",
  "address": "12 Model Town",
  "city": "Moradabad",
  "state": "Uttar Pradesh",
  "coordinates": { "latitude": 28.8386, "longitude": 78.7733 },
  "parcelGeometry": { "xMin": 0, "xMax": 20, "yMin": 0, "yMax": 15 },
  "units": [
    {
      "unitName": "Basement 1",
      "unitType": "basement",
      "level": -1,
      "zMin": -3,
      "zMax": 0,
      "ownerName": "Aarav Sharma",
      "useType": "Parking",
      "geometry": { "xMin": 0, "xMax": 20, "yMin": 0, "yMax": 15 }
    },
    {
      "unitName": "Ground Floor",
      "unitType": "floor",
      "level": 0,
      "zMin": 0,
      "zMax": 3.2,
      "ownerName": "Aarav Sharma",
      "useType": "Commercial",
      "geometry": { "xMin": 0, "xMax": 20, "yMin": 0, "yMax": 15 }
    }
  ]
}
```

## Identifier design

- Parcel: `U3D-<parcel-hash>-<random-token>`
- Vertical unit: `<parent-ULPIN>-<unit-hash>-<random-token>`

The random component makes accidental collisions highly unlikely; MongoDB unique indexes enforce uniqueness. A production identifier design should use a formally governed allocation service and authoritative cadastral references.

## Topology rules implemented

1. Parcel and unit footprints must have positive width and depth.
2. Each unit must have `zMin < zMax`.
3. Each unit footprint must lie inside its parent parcel footprint.
4. Two units are flagged if their 3D axis-aligned bounding boxes overlap by more than 1 mm in all three dimensions.

This is a teaching implementation, not a complete cadastral topology engine. Real cadastral validation also needs coordinate reference systems, survey accuracy, legal easements, shared/common areas, polygon geometry, and jurisdiction-specific rules.

## Troubleshooting

- **MongoDB connection error:** check that MongoDB is running and `.env` has the correct URI.
- **JWT secret error:** set a non-empty `JWT_SECRET` in `.env`.
- **Port in use:** change `PORT` in `.env`.
- **Blank 3D view:** use a modern browser with WebGL enabled and an internet connection for the Three.js CDN.
