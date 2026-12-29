# MgO

In `MgO/`, once with main and once with this branch:

    lineshape --dielectric --temperature 300 -qg 12 12 12 --meshtype 1 --nosym

and then

    import h5py

    f = h5py.File("outfile.dielectric_response.hdf5")["susceptibility"]
    x = f["frequency"][()]
    chi_1, chi_2, chi_3 = [f[c][1, 1] + f[c][2, 2] for c in ("chi_1_im", "chi_2_im", "chi_3_im")]

    for a, b in (11, 12.5), (18, 24), (24, 31):
        r = (x > a) & (x < b)
        print(f"{a}-{b} THz: chi_2 {100 * chi_2[r].sum() / chi_1[r].sum():.2f} %, chi_3 {100 * chi_3[r].sum() / chi_1[r].sum():.2f} %")

gives `chi_2` and `chi_3` in % of `chi_1`:

| THz | `chi_2`, main | `chi_2`, PR | `chi_3`, main | `chi_3`, PR |
|---|---:|---:|---:|---:|
| 11-12.5 (TO peak) | 0.00 % | 0.00 % | 0.00 % | 0.05 % |
| 18-24 | 1.39 % | 0.35 % | 0.00 % | -4.78 % |
| 24-31 | 5.28 % | 1.32 % | 0.00 % | 6.60 % |
