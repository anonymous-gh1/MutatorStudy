# Artifact

This repository contains the artifact accompanying our paper, including the source code of an **extended version of AFLNet** with support for configurable **mutator switches**. These switches allow fine-grained control over mutator categories and splicing during fuzzing.

## 📂 Repository Contents

* The source code of extended AFLNet modified to support mutator switches.
* [Experimental Outputs (Link)](https://1drv.ms/u/c/725f1208d06f2940/EZO8rPcY6HxKq2VPCRMWbO8BFDrISmFa2oi9jJf6PRv28A?e=GTEisc): The raw output from our experiments as presented in the paper.

  > **Note:** The uncompressed dataset occupies approximately **300 GB** of disk space.

## 🚀 Mutator Switches

We introduce two command-line options to selectively enable or disable categories of havoc mutators in AFLNet:

* `-U<bitstring>` — controls **mutation type categories**.
* `-A<bitstring>` — controls **mutation granularity categories**.

Only **one** of these options can be used in a single fuzzing run. Using both `-U` and `-A` simultaneously is **not allowed**.

Each `<bitstring>` is a sequence of `1`s and `0`s, with each bit (from **right to left**) representing whether a specific category is enabled (`1`) or disabled (`0`).

### 🔹 Mutation Type Categories (`-U` option)

The bitstring for `-U` controls the following **8 mutation type categories**, from **right to left**:

| Bit Position | Category Name           |
| ------------ | ----------------------- |
| 0 (LSB)      | T<sub>*Bitflip*</sub>     |
| 1            | T<sub>*Interesting*</sub> |
| 2            | T<sub>*Arithmetic*</sub>  |
| 3            | T<sub>*RandomByte*</sub>  |
| 4            | T<sub>*Delete*</sub>      |
| 5            | T<sub>*BlockDup*</sub>    |
| 6            | T<sub>*Token*</sub>       |
| 7 (MSB)      | T<sub>*Region*</sub>      |

**Example:**

* `-U11111111` enables all mutation type categories.
* `-U10000000` enables only the *T<sub>Region</sub>* category.

---

### 🔸 Mutation Granularity Categories (`-A` option)

The bitstring for `-A` controls the following **5 mutation granularity categories**, again from **right to left**:

| Bit Position | Category Name     |
| ------------ | ----------------- |
| 0 (LSB)      | G<sub>*Bit*</sub>     |
| 1            | G<sub>*Byte*</sub> |
| 2            | G<sub>*Word*</sub>  |
| 3            | G<sub>*Dword*</sub>  |
| 4 (MSB)      | G<sub>*S*</sub>   |

**Example:**

* `-A00001` enables only *G<sub>Bit</sub>* category.

---

###  Disabling Splicing

To disable splicing during fuzzing, simply add the `-H` option.

---


## 🔧 Usage

Other than the added mutator switches, the usage of this AFLNet version remains identical to the original AFLNet.

For details on how to use AFLNet, please refer to [README-AFLNet.md](./README-AFLNet.md) included in this repository.

## 📜 License

This artifact is licensed under the [Apache License 2.0](./LICENSE).

