def run(argv, categories):
    parser = lambda subparsers: _add_command_parsers(categories, subparsers)
    category_opt = cfg.SubCommandOpt("category",
                                     title="Command categories",
                                     help="Available categories",
                                     handler=parser)
    CONF.register_cli_opt(category_opt)

    help_msg = ("Additional custom plugin locations. Multiple files or "
                "directories may be specified. All plugins in the specified"
                " directories and subdirectories will be imported. Plugins in"
                " /opt/phantasos/plugins and ~/.phantasos/plugins will always be "
                "imported.")

    CONF.register_cli_opt(cfg.ListOpt("plugin-paths",
                                      default=os.environ.get(
                                          "PHANTASOS_PLUGIN_PATHS"),
                                      help=help_msg))
    try:
        papi = api.API(config_args=argv[1:])
    except exceptions.PhantasosException as e:
        print e
        return 2
    if CONF.category.name == "version":
        print(CONF.version)
        return 0
    fn = CONF.category.action_fn
    fn_args = [encodeutils.safe_decode(arg)
               for arg in CONF.category.action_args]
    fn_args.insert(0, papi)
    fn_kwargs = {}
    for k in CONF.category.action_kwargs:
        v = getattr(CONF.category, "action_kwarg_" + k)
        if v is None:
            continue
        if isinstance(v, six.string_types):
            v = encodeutils.safe_decode(v)
        fn_kwargs[k] = v

    try:
        validate_args(fn, *fn_args, **fn_kwargs)
    except MissingArgs as e:
        print(fn.__doc__)
        CONF.print_help()
        print("Missing arguments:")
        for missing in e.missing:
            for arg in fn.args:
                if arg[1].get("dest", "").endswith(missing):
                    print(" " + arg[0][0])
                    break
        return 1

    try:
        validate_deprecated_args(argv, fn)

        if getattr(fn, "_suppress_warnings", False):
            with warnings.catch_warnings():
                warnings.simplefilter("ignore")
                ret = fn(*fn_args, **fn_kwargs)
        else:
            ret = fn(*fn_args, **fn_kwargs)
        return ret

    except (IOError, TypeError, ValueError,
            exceptions.PhantasosException) as e:
        if logging.is_debug():
            LOG.exception(e)
        else:
            print(e)
        return 1
        print e
        print "Looks like phantasos can't connect to its DB."
        print "Make sure that connection string in phantasos.conf is proper:"
        print CONF.database.connection
        return 1
    except Exception:
        print(_("Command failed, please check log for more info"))
        raise