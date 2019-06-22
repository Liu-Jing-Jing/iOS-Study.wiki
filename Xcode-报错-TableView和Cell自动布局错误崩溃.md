Welcome to the iOS-Study wiki!


Assertion failure in -[UITableView _configureCellForDisplay:forIndexPath:], /BuildRoot/Library/Caches/com.apple.xbs/Sources/UIKitCore_Sim/UIKit-3698.103.12/UITableView.m:9655
2019-06-22 16:42:42.762176+0800 EMS[4044:1161412] *** Terminating app due to uncaught exception 'NSInternalInconsistencyException', reason: 'UITableView (<UITableView: 0x7f802003e400; frame = (188 50; 360 210); clipsToBounds = YES; autoresize = RM+BM; gestureRecognizers = <NSArray: 0x60000176a2b0>; layer = <CALayer: 0x60000197d860>; contentOffset: {0, 0}; contentSize: {360, 44}; adjustedContentInset: {0, 0, 0, 0}>) failed to obtain a cell from its dataSource (<MainViewController: 0x7f801fe0e710>)'
*** First throw call stack:
(
	0   CoreFoundation                      0x000000010b75d6fb __exceptionPreprocess + 331
	1   libobjc.A.dylib                     0x000000010ad01ac5 objc_exception_throw + 48
	2   CoreFoundation                      0x000000010b75d482 +[NSException raise:format:arguments:] + 98
	3   Foundation                          0x000000010a74f927 -[NSAssertionHandler handleFailureInMethod:object:file:lineNumber:description:] + 194
	4   UIKitCore                           0x000000011027b99f -[UITableView _configureCellForDisplay:forIndexPath:] + 433
	5   UIKitCore                           0x000000011028e6bf -[UITableView _createPreparedCellForGlobalRow:withIndexPath:willDisplay:] + 911
	6   UIKitCore                           0x000000011028eb65 -[UITableView _createPreparedCellForGlobalRow:willDisplay:] + 73
	7   UIKitCore                           0x0000000110256d20 -[UITableView _updateVisibleCellsNow:isRecursive:] + 2870
	8   UIKitCore                           0x0000000110276e37 -[UITableView layoutSubviews] + 165
	9   UIKitCore                           0x00000001105239c1 -[UIView(CALayerDelegate) layoutSublayersOfLayer:] + 1417
	10  QuartzCore                          0x0000000111a94eae -[CALayer layoutSublayers] + 173
	11  QuartzCore                          0x0000000111a99b88 _ZN2CA5Layer16layout_if_neededEPNS_11TransactionE + 396
	12  QuartzCore                          0x0000000111aa5ee4 _ZN2CA5Layer28layout_and_display_if_neededEPNS_11TransactionE + 72
	13  QuartzCore                          0x0000000111a153aa _ZN2CA7Context18commit_transactionEPNS_11TransactionE + 328
	14  QuartzCore                          0x0000000111a4c584 _ZN2CA11Transaction6commitEv + 608
	15  QuartzCore                          0x0000000111a4cede _ZN2CA11Transaction17observer_callbackEP19__CFRunLoopObservermPv + 76
	16  CoreFoundation                      0x000000010b6c40f7 __CFRUNLOOP_IS_CALLING_OUT_TO_AN_OBSERVER_CALLBACK_FUNCTION__ + 23
	17  CoreFoundation                      0x000000010b6be5be __CFRunLoopDoObservers + 430
	18  CoreFoundation                      0x000000010b6bec31 __CFRunLoopRun + 1505
	19  CoreFoundation                      0x000000010b6be302 CFRunLoopRunSpecific + 626
	20  GraphicsServices                    0x0000000113c672fe GSEventRunModal + 65
	21  UIKitCore                           0x0000000110055ba2 UIApplicationMain + 140
	22  EMS                                 0x000000010a41ef40 main + 112
	23  libdyld.dylib                       0x000000010d7fb541 start + 1
)
libc++abi.dylib: terminating with uncaught exception of type NSException