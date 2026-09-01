This method is possible on linux with the required [[Dependencies]]:

    from thoipapy.predict import get_md5_checksum, run_THOIPA_prediction
    from thoipapy.utils import make_sure_path_exists

    protein_name = "ERBB3"
    TMD_seq = "MALTVIAGLVVIFMMLGGTFL"
    full_seq = "MVQNECRPCHENCTQGCKGPELQDCLGQTLVLIGKTHLTMALTVIAGLVVIFMMLGGTFLYWRGRRIQNKRAMRRYLERGESIEPLDPSEKANKVLA"
    out_dir = "/path/to/your/desired/output/folder"
    make_sure_path_exists(out_dir)
    md5 = get_md5_checksum(TMD_seq, full_seq)
    run_THOIPA_prediction(protein_name, md5, TMD_seq, full_seq, out_dir)

Set `THOIPA_LOCAL_BLAST_DB` to your local BLAST database before running (see [[Standalone predictions on linux]]). Without it, homologues are fetched from NCBI, which also requires `THOIPA_NCBI_CONTACT_EMAIL` to be set.

See linux [[Dependencies]] and installation instructions.
