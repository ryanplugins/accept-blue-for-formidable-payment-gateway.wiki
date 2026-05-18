# Hooks & Filters

## Before Payment

do_action(
    'frm_acceptblue_before_payment',
    $entry,
    $form
);

## After Payment

do_action(
    'frm_acceptblue_after_payment',
    $transaction
);

## Payment Result Filter

apply_filters(
    'frm_acceptblue_payment_result',
    $response
);