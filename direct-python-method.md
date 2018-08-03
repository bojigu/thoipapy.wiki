This method is possible on linux with the required [[Dependencies]]:

    from thoipapy.thoipa import get_md5_checksum, run_THOIPA_prediction
    from thoipapy.utils import make_sure_path_exists

    protein_name = "ERBB3"
    TMD_seq = "MALTVIAGLVVIFMMLGGTFL"
    full_seq = "MVQNECRPCHENCTQGCKGPELQDCLGQTLVLIGKTHLTMALTVIAGLVVIFMMLGGTFLYWRGRRIQNKRAMRRYLERGESIEPLDPSEKANKVLA"
    out_dir = "/path/to/your/desired/output/folder"
    make_sure_path_exists(out_dir)
    md5 = get_md5_checksum(TMD_seq, full_seq)
    run_THOIPA_prediction(protein_name, md5, TMD_seq, full_seq, out_dir)

See linux [[Dependencies]] and installation instructions.

If you've never coded before:
* grab [a book](https://www.amazon.com/Head-First-Python-Brain-Friendly-Guide/dp/1449382673)
* watch a [MOOC](https://www.udemy.com/python-for-data-science-and-machine-learning-bootcamp/), and
* learn python.