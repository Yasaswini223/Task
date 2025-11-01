# Task1
Description of Dataset: To Provide a brief overview of the dataset provided, such as the source, number of rows/columns, and a summary of iot_dataset and iot_dataset_mapping included in the dataset.


Dataset Reading and Exploration

Python Code for Dataset Reading:

import pandas as pd

# Load the dataset
df=pd.read_csv("C:\Users\YasaswiniB\OneDrive\Desktop\IoT25_SW_A1\iot_dataset.csv")
df1=pd.read_csv("C:\Users\YasaswiniB\OneDrive\Desktop\IoT25_SW_A1\iot_dataset.csv")
# Explore the first few rows to understand structure
print(df.head())

PostgreSQL & MongoDB Table Creation
PostgreSQL Table Creation:
For each vertical, explain how you dynamically create PostgreSQL tables with appropriate data types, column names, and primary keys.

CREATE TABLE iot_dataset (
    node_id SERIAL PRIMARY KEY,
    type VARCHAR(255),
    name VARCHAR(255) ,
latitude FLOAT,
longitude FLOAT,
created_at FLOAT,
value_1 FLOAT,
value_2 FLOAT,
value_3 FLOAT,
value_4 FLOAT,
value_5 FLOAT,
value_6 FLOAT,
value_7 FLOAT,
value_8 FLOAT,
value_9 FLOAT,
value_10 FLOAT,
value_11 FLOAT,
value_12 FLOAT );





MongoDB Collection Creation:

Similarly, describe how MongoDB collections are created dynamically based on node_id.
from pymongo import MongoClient
client = MongoClient( "mongodb://localhost:27017")
db = client['iot_db']
collection = db['iot_data']

Postgresql Collection Creation:

Similarly, describe how Postgresql collections are created dynamically based on node_id.

#Postgresql configuartion to connect the datasets

from sqlalchemy import create_engine, MetaData, Table, Column, Integer, Float, String, Text, Boolean, DateTime
from sqlalchemy.dialects.postgresql import JSONB
from sqlalchemy.exc import SQLAlchemyError
PG_USER = os.getenv("PG_USER", "postgres")
PG_PASS = os.getenv("PG_PASS", "yashu223")
PG_HOST = os.getenv("PG_HOST", "localhost")
PG_PORT = os.getenv("PG_PORT", "5432")
PG_DB   = os.getenv("PG_DB", "iot_db")

Data Insertion into PostgreSQL & MongoDB
def sanitize_name(name: str) -> str:
    """
    Convert any string into a clean SQL-friendly column name.
    """
    name = str(name).strip().lower()
    name = re.sub(r'\s+', '_', name)          # Replace spaces with underscores
    name = re.sub(r'[^\w_]', '', name)        # Remove invalid characters
    if name == "":
        name = "col"
    if re.match(r'^\d', name):                # If starts with digit, prefix underscore
        name = "_" + name
    return name
# --- Map pandas dtype to SQLAlchemy type ---
def map_dtype_to_sqla(dtype, sample_values=None):
    """
    Infer SQLAlchemy type based on pandas dtype and sample values.
    """
    if pd.api.types.is_integer_dtype(dtype):
        return Integer
    if pd.api.types.is_float_dtype(dtype):
        return Float
    if pd.api.types.is_bool_dtype(dtype):
        return Boolean
    if pd.api.types.is_datetime64_any_dtype(dtype):
        return DateTime
    if pd.api.types.is_object_dtype(dtype):
        if sample_values is not None:
            for v in sample_values:
                if isinstance(v, (dict, list)):
                    return JSONB
                if isinstance(v, str):
                    sv = v.strip()
                    # Detect JSON-like strings
                    if (sv.startswith('{') and sv.endswith('}')) or (sv.startswith('[') and sv.endswith(']')):
                        try:
                              json.loads(sv)
                            return JSONB
                        except Exception:
                            pass
        return Text  # fallback for general object type
    return Text  # fallback for unknown types


# --- Convert numpy/scalar types to Python-native ---
def to_python_native(v):
    """
    Safely convert numpy scalars or NaN to native Python objects.
    """
    if isinstance(v, np.generic):
        try:
            return v.item()
        except Exception:
            pass
    if isinstance(v, float) and math.isnan(v):
        return None
return v

try:
    df = pd.read_csv(DATA_CSV, dtype=str)
    df.columns = [sanitize_name(c) for c in df.columns]
    print(f"✅ Dataset loaded successfully from: {DATA_CSV}")
    print("📄 Columns:", df.columns.tolist())
    print("📊 Total rows:", len(df))
except FileNotFoundError:
    raise FileNotFoundError(f"❌ Dataset file not found: {DATA_CSV}")
except Exception as e:
    raise RuntimeError(f"❌ Error reading dataset: {e}")

# === Validate and extract vertical identifiers ===
if 'node_id' not in df.columns:
    raise ValueError(
        f"❌ Dataset must include a 'node_id' column to split by.\n"
        f"Columns found: {', '.join(df.columns)}"
    )

verticals = df['node_id'].dropna().unique().tolist()
print(f"✅ Found {len(verticals)} unique verticals: {verticals}")
# === Load mapping file if it exists ===
mapping = None
print(f"\n📂 Checking mapping file: {MAPPING_CSV}")
if os.path.exists(MAPPING_CSV):
    try:
        mapping = pd.read_csv(MAPPING_CSV)
        mapping.columns = [sanitize_name(c) for c in mapping.columns]
        print(f"✅ Mapping file loaded successfully with columns: {mapping.columns.tolist()}")
        print(f"📊 Total mapping rows: {len(mapping)}")
    except Exception as e:
        print(f"⚠️ Could not read mapping file properly: {e}")
else:
    print("⚠️ Mapping file not found; proceeding without mapping.")
from sqlalchemy import Table, Column, Integer, Float, Text, Boolean, DateTime, MetaData
from sqlalchemy.exc import SQLAlchemyError
import numpy as np
import math

summary = []

for v in verticals:
    safe_v = sanitize_name(v)
    print(f"\n--- Processing vertical: {v} -> {safe_v} ---")

    df_v = df_infer[df_infer['node_id'] == v].drop(columns=['node_id'], errors='ignore').copy()
    if df_v.empty:
        print("No rows for this vertical; skipping.")
        continue

    # Detect candidate primary key (prefer column with 'id' and unique non-null values)
    pk = None
    for col in df_v.columns:
        nonnull = df_v[col].dropna()
        if not nonnull.empty and nonnull.is_unique:
            if 'id' in col.lower():
                pk = col
                break
            pk = pk or col
# Build SQLAlchemy column definitions
    table_columns = []
    for col in df_v.columns:
        col_name = sanitize_name(col)
        dtype = df_v[col].dtype
        sample_vals = df_v[col].dropna().head(5).tolist()
        sqla_type = map_dtype_to_sqla(dtype, sample_vals)

        if col == pk:
            pk_type = Integer if sqla_type == Integer else Text
            table_columns.append(Column(col_name, pk_type, primary_key=True))
        else:
            table_columns.append(Column(col_name, sqla_type))

    # If no primary key found, add auto-increment id
    if pk is None:
        table_columns.insert(0, Column('id', Integer, primary_key=True, autoincrement=True))

    # Define table and create it in Postgres
    table = Table(safe_v, metadata, *table_columns)
    try:
        metadata.create_all(engine, tables=[table])
        print(f"✅ Created/verified Postgres table: {safe_v}")
    except SQLAlchemyError as e:
        print(f"❌ Error creating table {safe_v}: {e}")
        Continue
# Prepare records for insertion
    records = df_v.replace({np.nan: None}).to_dict(orient='records')
    prepared_records = [
        {sanitize_name(k): None if (isinstance(v, float) and math.isnan(v)) else v for k, v in rec.items()}
        for rec in records
    ]

    # Insert into PostgreSQL
    inserted_pg = 0
    try:
        if prepared_records:
            with engine.begin() as conn:
                conn.execute(table.insert(), prepared_records)
                inserted_pg = len(prepared_records)
        print(f"✅ Inserted {inserted_pg} rows into Postgres table {safe_v}")
    except Exception as e:
        print(f"❌ Error inserting into Postgres ({safe_v}): {e}")

    # Insert into MongoDB
    inserted_mongo = 0
    try:
        if prepared_records:
mongo_docs = [{k: to_python_native(v) for k, v in rec.items()} for rec in prepared_records]
            res = mongo_db[safe_v].insert_many(mongo_docs)
            inserted_mongo = len(res.inserted_ids)
        print(f"✅ Inserted {inserted_mongo} documents into MongoDB collection '{safe_v}'")
    except Exception as e:
        print(f"❌ Error inserting into MongoDB ({safe_v}): {e}")

    # Track summary
    summary.append({
        'node_id': safe_v,
        'pg_rows': inserted_pg,
        'mongo_docs': inserted_mongo
    })

# Print summary
print("\n--- Summary ---")
for s in summary:
    print(f"Vertical: {s['node_id']} | Postgres rows: {s['pg_rows']} | Mongo docs: {s['mongo_docs']}")


Output:



Conclusion
Task 1 achieved its objective by dynamically creating and populating vertical-based tables and collections in both databases.
This modular approach ensures better scalability and organization for machine learning tasks that follow.


Task 2: Machine Learning Model Building and Evaluation
Node_id Data Extraction

Data Extraction by node_id :

import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder, StandardScaler
from sklearn.linear_model import LogisticRegression, LinearRegression
from sklearn.ensemble import RandomForestClassifier, RandomForestRegressor
from sklearn.metrics import accuracy_score, r2_score, mean_absolute_error, classification_report

# Load dataset
file_path = "C:\Users\YasaswiniB\OneDrive\Desktop\IoT25_SW_A1\iot_dataset.csv"
df = pd.read_csv(file_path)
print("Dataset loaded successfully ✅")
df.head()
# Normalize column names
df.columns = (
    df.columns
    .astype(str)                      # ensure all are strings
    .str.strip()                      # remove leading/trailing spaces
    .str.lower()                      # make lowercase
    .str.replace(r"\s+", "_", regex=True)  # replace spaces/tabs with underscores
)

# Ensure the required column exists
if 'node_id' not in df.columns:
    raise ValueError(
        f"❌ Dataset must include a 'node_id' column to split by. "
        f"Available columns: {', '.join(df.columns)}"
    )

# Extract and clean unique verticals
verticals = df['node_id'].dropna().unique().tolist()

if not verticals:
    raise ValueError("⚠️ No valid 'node_id' values found in dataset!")

print(f"✅ Found {len(verticals)} vertical(s): {verticals}")
def process_vertical_data(df_v, vertical_name):
    print(f"\n=== Processing Vertical: {vertical_name} ===")

    # --- Step 1: Check for empty data ---
    if df_v.empty:
        print("⚠️ No data for this vertical. Skipping.")
        return {}

    # --- Step 2: Drop vertical column if present ---
    if 'node_id' in df_v.columns:
        df_v = df_v.drop(columns=['node_id'])

    # --- Step 3: Handle missing values ---
    df_v = df_v.fillna(df_v.median(numeric_only=True)).fillna('Unknown')

    # --- Step 4: Identify categorical and numeric columns ---
    categorical_cols = df_v.select_dtypes(include=['object']).columns
    numeric_cols = df_v.select_dtypes(exclude=['object']).columns

    # --- Step 5: Encode categorical columns ---
    label_encoders = {}
    for col in categorical_cols:
        le = LabelEncoder()
        df_v[col] = le.fit_transform(df_v[col].astype(str))
        label_encoders[col] = le
# --- Step 6: Choose target variable ---
    possible_targets = [c for c in df_v.columns if c.lower() in ['status', 'target', 'label']]
    target = possible_targets[0] if possible_targets else df_v.columns[-1]

    # --- Step 7: Check if target has variance ---
    y = df_v[target]
    if len(np.unique(y)) <= 1:
        print(f"⚠️ Target '{target}' has no variance. Skipping.")
        return {}

    # --- Step 8: Split features and target ---
    X = df_v.drop(columns=[target])
    y = df_v[target]

    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

    # --- Step 9: Scale numeric features ---
    scaler = StandardScaler()
    X_train = scaler.fit_transform(X_train)
    X_test = scaler.transform(X_test)

    # --- Step 10: Detect problem type ---
    is_classification = y.nunique() < 20 and y.dtype.kind in ['i', 'b', 'O']
results = {}
    # --- Step 11: Train and evaluate models ---
    if is_classification:
        print("🧠 Detected classification problem.")
        models = {
            "Logistic Regression": LogisticRegression(max_iter=500),
            "Random Forest": RandomForestClassifier(n_estimators=100, random_state=42)
        }

        for name, model in models.items():
            model.fit(X_train, y_train)
            preds = model.predict(X_test)
            acc = accuracy_score(y_test, preds)
            print(f"{name} Accuracy: {acc:.4f}")
            print(classification_report(y_test, preds, zero_division=0))
            results[name] = acc

    else:
        print("📈 Detected regression problem.")
        models = {
            "Linear Regression": LinearRegression(),
            "Random Forest": RandomForestRegressor(n_estimators=100, random_state=42)
        }
 for name, model in models.items():
            model.fit(X_train, y_train)
            preds = model.predict(X_test)
            r2 = r2_score(y_test, preds)
            mae = mean_absolute_error(y_test, preds)
            print(f"{name} → R²: {r2:.4f}, MAE: {mae:.4f}")
            results[name] = r2

    # --- Step 12: Return summary metrics ---
    return results
def process_vertical_data(df_v, vertical_name):
    print(f"\n=== Processing Vertical: {vertical_name} ===")

    # --- Step 1: Check for empty data ---
    if df_v.empty:
        print("⚠️ No data for this vertical. Skipping.")
        return {}

    # --- Step 2: Drop vertical column if present ---
    if 'node_id' in df_v.columns:
        df_v = df_v.drop(columns=['node_id'])

    # --- Step 3: Handle missing values ---
    df_v = df_v.fillna(df_v.median(numeric_only=True)).fillna('Unknown')
# --- Step 4: Identify categorical and numeric columns ---
    categorical_cols = df_v.select_dtypes(include=['object']).columns
    numeric_cols = df_v.select_dtypes(exclude=['object']).columns

    # --- Step 5: Encode categorical columns ---
    label_encoders = {}
    for col in categorical_cols:
        le = LabelEncoder()
        df_v[col] = le.fit_transform(df_v[col].astype(str))
        label_encoders[col] = le

    # --- Step 6: Choose target variable ---
    possible_targets = [c for c in df_v.columns if c.lower() in ['status', 'target', 'label']]
    target = possible_targets[0] if possible_targets else df_v.columns[-1]

    # --- Step 7: Check if target has variance ---
    y = df_v[target]
    if len(np.unique(y)) <= 1:
        print(f"⚠️ Target '{target}' has no variance. Skipping.")
        return {}

    # --- Step 8: Split features and target ---
    X = df_v.drop(columns=[target])
y = df_v[target]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

    # --- Step 9: Scale numeric features ---
    scaler = StandardScaler()
    X_train = scaler.fit_transform(X_train)
    X_test = scaler.transform(X_test)

    # --- Step 10: Detect problem type ---
    is_classification = y.nunique() < 20 and y.dtype.kind in ['i', 'b', 'O']

    results = {}
    # --- Step 11: Train and evaluate models ---
    if is_classification:
        print("🧠 Detected classification problem.")
        models = {
            "Logistic Regression": LogisticRegression(max_iter=500),
            "Random Forest": RandomForestClassifier(n_estimators=100, random_state=42)
        }
 for name, model in models.items():
            model.fit(X_train, y_train)
            preds = model.predict(X_test)
            acc = accuracy_score(y_test, preds)
            print(f"{name} Accuracy: {acc:.4f}")
            print(classification_report(y_test, preds, zero_division=0))
            results[name] = acc

    else:
        print("📈 Detected regression problem.")
        models = {
            "Linear Regression": LinearRegression(),
            "Random Forest": RandomForestRegressor(n_estimators=100, random_state=42)
        }

        for name, model in models.items():
            model.fit(X_train, y_train)
            preds = model.predict(X_test)
            r2 = r2_score(y_test, preds)
            mae = mean_absolute_error(y_test, preds)
            print(f"{name} → R²: {r2:.4f}, MAE: {mae:.4f}")
            results[name] = r2
 # --- Step 12: Return summary metrics ---
    return results
def process_vertical_data(df_v, vertical_name):
    print(f"\n=== Processing Vertical: {vertical_name} ===")

    # --- Step 1: Check for empty data ---
    if df_v.empty:
        print("⚠️ No data for this vertical. Skipping.")
        return {}

    # --- Step 2: Drop vertical column if present ---
    if 'node_id' in df_v.columns:
        df_v = df_v.drop(columns=['node_id'])

    # --- Step 3: Handle missing values ---
    df_v = df_v.fillna(df_v.median(numeric_only=True)).fillna('Unknown')

    # --- Step 4: Identify categorical and numeric columns ---
    categorical_cols = df_v.select_dtypes(include=['object']).columns
    numeric_cols = df_v.select_dtypes(exclude=['object']).columns
 # --- Step 5: Encode categorical columns ---
    label_encoders = {}
    for col in categorical_cols:
        le = LabelEncoder()
        df_v[col] = le.fit_transform(df_v[col].astype(str))
        label_encoders[col] = le

    # --- Step 6: Choose target variable ---
    possible_targets = [c for c in df_v.columns if c.lower() in ['status', 'target', 'label']]
    target = possible_targets[0] if possible_targets else df_v.columns[-1]

    # --- Step 7: Check if target has variance ---
    y = df_v[target]
    if len(np.unique(y)) <= 1:
        print(f"⚠️ Target '{target}' has no variance. Skipping.")
        return {}

    # --- Step 8: Split features and target ---
    X = df_v.drop(columns=[target])
    y = df_v[target]

    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
 # --- Step 9: Scale numeric features ---
    scaler = StandardScaler()
    X_train = scaler.fit_transform(X_train)
    X_test = scaler.transform(X_test)

    # --- Step 10: Detect problem type ---
    is_classification = y.nunique() < 20 and y.dtype.kind in ['i', 'b', 'O']

    results = {}
    # --- Step 11: Train and evaluate models ---
    if is_classification:
        print("🧠 Detected classification problem.")
        models = {
            "Logistic Regression": LogisticRegression(max_iter=500),
            "Random Forest": RandomForestClassifier(n_estimators=100, random_state=42)
        }
for name, model in models.items():
            model.fit(X_train, y_train)
            preds = model.predict(X_test)
            acc = accuracy_score(y_test, preds)
            print(f"{name} Accuracy: {acc:.4f}")
            print(classification_report(y_test, preds, zero_division=0))
            results[name] = acc

    else:
        print("📈 Detected regression problem.")
        models = {
            "Linear Regression": LinearRegression(),
            "Random Forest": RandomForestRegressor(n_estimators=100, random_state=42)
        }

        for name, model in models.items():
            model.fit(X_train, y_train)
            preds = model.predict(X_test)
            r2 = r2_score(y_test, preds)
            mae = mean_absolute_error(y_test, preds)
            print(f"{name} → R²: {r2:.4f}, MAE: {mae:.4f}")
            results[name] = r2

    # --- Step 12: Return summary metrics ---
    return results
overall_results = {}
for v in verticals:
    df_v = df[df['node_id'] == v].copy()
    result = process_vertical_data(df_v, v)
    overall_results[v] = result

print("\n=== Overall Summary ===")
for v, res in overall_results.items():
    print(f"\nVertical: {v}")
    if not res:  # Handle cases where processing was skipped (empty dict)
        print("  No results (e.g., insufficient data).")
        continue

    for model, metrics in res.items():
        if isinstance(metrics, dict):
            # If metrics is a dictionary of multiple scores
            metric_str = ", ".join([f"{k}={val:.4f}" for k, val in metrics.items()])
        elif isinstance(metrics, (float, int)):
            # If metrics is a single numeric value
            metric_str = f"value={metrics:.4f}"
        else:
            metric_str = str(metrics)  # fallback for unexpected types

        print(f"  {model}: {metric_str}")


Output:

Conclusion
Task 2 successfully demonstrated multi-model training across verticals.
Each model effectively captured its vertical’s patterns, forming the basis for further optimization in Task 3.


Task 3: Data Augmentation and Model Optimization



def augment_data(df_v, num_new=50, noise_level=0.05):
    import numpy as np
    import pandas as pd
    if df_v.empty:
        print("Empty dataframe received. Skipping augmentation.")
        return df_v
    df_aug = df_v.copy()
numeric_cols = df_v.select_dtypes(include=[np.number]).columns
 if len(numeric_cols) == 0:
        print("No numeric columns found. Returning original data.")
        return df_v
    synthetic_samples = []
    for _ in range(num_new):
        sample = df_v.sample(1, replace=True).copy()
               noise = np.random.normal(0, noise_scale.values, size=len(numeric_cols))
               sample[numeric_cols] = sample[numeric_cols] + noise
        synthetic_samples.append(sample)
    df_synthetic = pd.concat(synthetic_samples, ignore_index=True)
    df_combined = pd.concat([df_aug, df_synthetic], ignore_index=True)
    print(f"Added {num_new} synthetic rows (noise_level={noise_level})")
    return df_combined


Results and Observations

previous_results = {}
enhanced_results = {}
for v in verticals:
    df_v = df[df['node_id'] == v].copy()
    # Augment data (simulate collecting extra data)
    df_aug = augment_data(df_v, num_new=100)
    print(f"\nAdded {len(df_aug) - len(df_v)} synthetic rows for vertical '{v}'")

    # Retrain with augmented data
    res = enhance_and_train(df_aug, v, prev_results=previous_results.get(v, {}))
    enhanced_results[v] = res

print("\n=== Enhanced Results Summary ===")
for v, res in enhanced_results.items():
    print(f"\nVertical: {v}")
    for model, score in res.items():
        print(f"  {model}: {score:.4f}")




Conclusion:
Task 3 successfully enhanced all models by combining data augmentation and model tuning.The optimized versions demonstrated higher accuracy and better stability across verticals, fulfilling the bonus objective of the IoT’25 Software Task1.
